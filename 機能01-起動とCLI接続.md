# 機能01 起動とCLI接続

**ひとことで言うと**: 拡張機能が Codex CLI と Claude Code CLI を見つけて起動し、会話のやりとりができる状態まで持っていく部分。

対象は `main` の `42a0711`（2026-09-18）。

![起動からCLI接続までの流れ](images/f01-startup.png)

*図: VSCodeが拡張機能を有効にしてから、2つのCLIへ接続するまでの流れ。*

## 何ができるか

- **CLIを自動で見つける**。`codex` と `claude` をPATHから探す。見つからなければ、インストール手順を開くボタン付きのエラーを出す
- **見つからないことを黙って無視しない**。実行ファイルの指定が間違っているときも、勝手に別のものへ切り替えずエラーとして知らせる
- **2つのCLIを同時に扱える**。片方だけ入っていても、入っている側は普通に使える
- **CLIの設定はCLI側のまま使える**。拡張機能で明示しなかった項目は `~/.codex/config.toml` や `~/.claude/settings.json` がそのまま効く

### CLIが見つからないときの表示

実行ファイルを解決できないと、次の2つのボタンが付いたエラー通知が出る。

| ボタン | 動き |
| --- | --- |
| インストール手順 | ブラウザでCLIの導入ページを開く（Claude Codeは `https://code.claude.com/docs/en/quickstart`） |
| 設定を開く | VSCodeの設定画面を `codex.executablePath` / `claude.executablePath` で絞り込んだ状態で開く |

同じ失敗が続く間、通知は1回だけ出る。会話を開くたびに同じダイアログが積み上がるのを防ぐため。出力パネル（`Agent Sessions`）へのログは毎回出る。

## 仕組み

### 実行ファイルの探し方

`src/codex/cliLocator.ts` の `resolveExecutable()` が両CLI共通の解決を担う。

1. 設定値（`codex.executablePath` / `claude.executablePath`）が **パス区切りを含む**なら、そのパスだけを見る。実行できなければ `setting-not-executable` で失敗する。**PATHへのフォールバックはしない**
2. パス区切りを含まない（既定の `codex` / `claude` のような名前だけ）なら、`PATH` の各ディレクトリを順に見る
3. どこにも無ければ `not-found`

1でフォールバックしないのは意図的な設計。指定を間違えたまま別のバイナリが動くと、間違いに気づけないため。

Windowsでは `PATHEXT` を見て `codex.exe` / `codex.cmd` のような候補も試す（`executableNameCandidates()`）。

### ホームディレクトリの決め方

| CLI | 優先順 |
| --- | --- |
| Codex | 設定 `codex.codexHome` → 環境変数 `CODEX_HOME` → `~/.codex` |
| Claude Code | 設定 `claude.configDir` → 環境変数 `CLAUDE_CONFIG_DIR` → `~/.claude` |

解決した値は起動時に出力パネルへ `CODEX_HOME=...` / `CLAUDE_CONFIG_DIR=...` として記録する。

### 2つのCLIの繋ぎ方が違う

同じ「CLIと話す」でも、プロトコルが根本的に違う。

| | Codex | Claude Code |
| --- | --- | --- |
| 起動の形 | `codex app-server` を1本常駐 | 1会話につき1プロセス常駐 |
| プロトコル | JSON-RPC（改行区切りJSON） | stream-json ＋ control protocol |
| 起動引数 | `app-server` のみ | `--print --input-format stream-json --output-format stream-json --verbose --include-partial-messages --replay-user-messages --permission-prompt-tool stdio` |
| セッションIDの決まり方 | 起動後にCLIが採番する（事後に紐付ける） | `--session-id <UUID>` で起動前に決められる |

`--permission-prompt-tool stdio` は承認機能の前提。これが無いと `--print` 経路のCLIは承認が必要なツール呼び出しを**拡張機能へ問い合わせないまま自動で拒否する**（実測: `bash -c "echo hi"` が `This command requires approval` で失敗し、`can_use_tool` が一度も届かない。CLI 2.1.229）。承認カード・ワークフローの危険判定・自動承認はすべてこの要求の到着が前提になっている。

### プロバイダ境界

CLIごとの事情（ファイル配置・引数・IDの紐付け方）は `AgentProvider`（`src/provider/types.ts`）の内側に閉じ込め、他の層はこのインターフェースだけを見る。

```typescript
export interface AgentProvider {
  readonly id: ProviderId;
  readonly label: string;
  readonly capabilities: ProviderCapabilities;
  readonly installUrl: string;
  readonly executableSettingKey: string;
  locate(): LocateResult;
  listSessions(options: ListOptions): Promise<ListResult>;
  tabTitle(session: Pick<SessionSummary, 'id' | 'threadName'>): string;
}
```

`capabilities` はCLIごとの「できること」の差をUIの出し分けに使う。Claude Code側は次のとおり。

| 能力 | Codex | Claude Code | 理由 |
| --- | --- | --- | --- |
| `fork` | できる | できる | |
| `forkFromTurn` | できる | **できない** | 途中のターンを指定して分岐する手段がCLIに無い |
| `archive` | できる | **できない** | 相当するCLIコマンドが無い |
| `delete` | できる | **できない** | transcriptを直接消すことはしない方針 |

## 実装詳細

### 起動時に組み立てるもの（`activate()`）

`src/extension.ts:311` の `activate()` が全体のDIを組み立てる。順序に意味がある部分だけ挙げる。

1. 出力チャンネル `Agent Sessions` とロガーを作る
2. 前回の異常終了で残ったレビュー材料（セカンドオピニオン用の一時ファイル）を掃除する。十分に古いものだけ消すので、別ウィンドウで使用中のものは巻き込まない
3. `CODEX_HOME` / `CLAUDE_CONFIG_DIR` を解決し、セッション履歴のストアを作る
4. `CodexProvider` と `ClaudeProvider` を `ProviderRegistry` へ登録する
5. `AppServerClient` を作り、**その後で** `store.attachThreadList(...)` を呼んで履歴取得の経路を事後に配線する。ストアの構築時点ではCodexの実行ファイル解決結果がまだ無いため

### 実行ファイル解決の再評価

`createExecutablePathResolver()`（`src/extension.ts:3270`）は「呼ばれるたびに解決し直す関数」を返す。起動時に一度だけ解決して固定しない。CLIを後から入れた場合や設定を変えた場合に、VSCodeを再起動せず追従できる。

失敗時の通知は `ResolutionNotificationTracker` で同じ失敗の間は1回に絞る。ログ（`log.error`）は毎回出す。

### 出力の読み取りと上限

改行区切りJSONを読む際、改行が来ないまま際限なくバッファへ連結するとメモリを食い潰す。上限を2種類持つ。

| 定数 | 値 | 用途 |
| --- | --- | --- |
| `MAX_LINE_BUFFER_BYTES` | 10MB | 一般の行バッファ。1メッセージに10MBの画像1枚が入っても壊れない大きさ |
| `MAX_APP_SERVER_LINE_BYTES` | 384MB | app-serverとのJSON-RPCのみ。`thread/fork` と `thread/resume` の応答は会話アイテムを全件含むため、会話量に比例して伸びる |

384MBという値には理由がある。V8の文字列長上限（`buffer.constants.MAX_STRING_LENGTH` = 536870888）より下でなければならない。`FrameBuffer` はチャンクを文字列へ連結してから上限を判定する作りで、上限が文字列長上限以上だと判定に到達する前に `RangeError: Invalid string length` で落ちるため（実測、2026-09-13）。384MBならおよそ900MiBのロールアウトまで通る。

上限を超えたら接続を切って再起動する。パース層（`src/codex/jsonRpc.ts`）は `overflow` フラグを立てるだけで、プロセスの生死は扱わない。

### プロセスの止め方

`killWithEscalation()`（`src/process/childProcess.ts`）は `SIGTERM` を送り、`KILL_ESCALATION_DELAY_MS`（3秒）待って終わらなければ `SIGKILL` へ上げる。短すぎると正常終了処理中のプロセスを巻き込み、長すぎるとハングしたプロセスの回収が遅れる。

### stdinへの書き込み

相手が死んだ後に `stdin.write()` すると `EPIPE` で拡張機能側の未捕捉例外になる。`src/process/stdinSafety.ts` の3つで守る。

- `canWriteStdin()` — 書き込み前の生存判定（`killed` / `destroyed` / `writable`）
- `safeWriteStdin()` — 判定を通ったときだけ書く
- `guardStdinErrors()` — `stdin` の `error` を購読する。判定と書き込みの間の競合は判定だけでは防げないため、必ず併用する

### 古い世代のプロセスからの出力を捨てる

再起動の直後、古いプロセスがまだ出力を吐き残していることがある。`AppServerConnection` は `this.proc !== proc` で世代のずれを検出し、古い世代からの通知・stdout・stderrを捨てる。

### ログのマスク

出力パネルへ書き出す直前に `maskForLog()` を一律で掛ける（`src/log.ts`）。Node.jsのfsエラーはパスをメッセージへ埋め込むため、そのままではOSのユーザー名が出る。

**限界がある**。隠せるのはURLのuserinfo、ホームディレクトリ配下のユーザー名、`Bearer <token>`、GitHubトークン（`gh[oprsu]_...`）、OpenAI/Anthropic系APIキー（`sk-...`）の形状のみ。JWT（`eyJ...`）、AWSアクセスキー（`AKIA...`）、Slackトークン（`xox[bpsr]-...`）は対象外でそのままログへ出る。「マスク済みだから安全」と考えてログを共有しないこと。

## 関連

- 主な実装: `src/extension.ts`、`src/provider/registry.ts`、`src/provider/types.ts`、`src/codex/cliLocator.ts`、`src/claude/cliLocator.ts`、`src/claude/argvBuilder.ts`、`src/appserver/connection.ts`、`src/codex/jsonRpc.ts`、`src/process/childProcess.ts`、`src/process/stdinSafety.ts`、`src/log.ts`
- 関連設定: [全設定一覧](全設定一覧) の「CLIの場所と起動引数」
- 次に読む: [機能02-履歴と会話管理](機能02-履歴と会話管理)
