# 機能08 MCPとhooksとskills

**ひとことで言うと**: CLIを拡張する仕組み（MCPサーバー、hooks、skills、plugins、apps）の一覧・状態表示・切り替え、そして他エージェントからの設定インポート。

対象は `main` の `3156f40`（2026-09-15）。

![CLIごとにできることの差](images/f08-capability-matrix.png)

*図: 拡張の仕組みごとに、CodexとClaude Codeで一覧・切替のどちらができるか。*

## 何ができるか

サイドバーの「設定」パネルに、CodexとClaude Codeそれぞれのタブがあり、そこへ一覧が出る。**できることはCLIによって非対称**。

| 仕組み | Codex | Claude Code |
| --- | --- | --- |
| MCPサーバー | 一覧・有効/無効の切替。**失敗理由は出せない** | 一覧・有効/無効の切替。**失敗理由も出る** |
| hooks | 一覧・信頼の管理 | 一覧のみ（信頼状態を返す経路が無い） |
| skills | 一覧・有効/無効の切替 | 一覧のみ（切替の経路がプロトコルに無い） |
| plugins | 一覧・インストール・アンインストール | 一覧・有効/無効・インストール・アンインストール |
| apps | 一覧（**読み取りのみ**） | ― |
| 設定インポート | 他エージェント（Codex / Gemini）から取り込む | 同左 |

`claude.reloadSkills`（skillsを読み直す）は、開いている会話それぞれに対して読み直しを指示する。

## 仕組み

### なぜCLIごとに差があるのか

この拡張機能は、CLIのプロトコルに**実在する経路だけ**を使う。存在しない操作をプロンプトや外部コマンドで代替すると、CLI側の安全機構を迂回したり、CLIの更新で黙って壊れたりするため。

各機能の調査は、スキーマの確認だけでなく実際にCLIを起動して応答を記録する形で行っている。以下の「できない」は実装の手抜きではなく、**観測した範囲で経路が存在しない**という事実。

### MCPサーバー

**Codex**: `mcpServerStatus/list` + `config/read` の2つを突き合わせる。

- `mcpServerStatus/list` はスレッドを開始していなくても呼べる。呼ぶとその場で（未接続なら）接続を試み、成功すれば `serverInfo` とツール定義一式が入って返る
- **無効化されたサーバーと、起動に失敗したサーバーは、この応答だけでは区別できない**。どちらも `serverInfo: null, tools: {}` になり、失敗理由を持つフィールドが型自体に無い
- 有効/無効は `config/read` の `config.mcp_servers.<name>.enabled` と突き合わせて判定する
- 切替は `config/value/write` → `config/mcpServer/reload` の2段階

失敗理由は `mcpServer/startupStatus/updated` 通知には乗る。だが**この通知はスレッドを開始した後、そのスレッド向けにしか届かない**（実測: スレッドを開始せず8秒観察してゼロ件）。設定パネルは会話を開かずに使うため、この通知には依存できない。

したがって設定パネルでは「有効なのに接続できない」状態を `unavailable` として**理由なしで**示す。

**Claude Code**: `mcp_status` が1回の要求で失敗理由（`error`）まで返す。通知の購読もスレッドの開始も要らない。切替は `mcp_toggle`（パラメータ名は `serverName`、camelCase）で、`.claude.json` に永続化されるため単発プロセスから切り替えても失われない。

### hooks

hooksは任意のコマンドを実行する仕組みで、特にプロジェクト側（リポジトリ内）で定義されたhookは**cloneしただけで任意コマンドが動く経路**になりうる。中身を隠さず全部見せ、既定は信頼しない方針。

Codexは信頼の管理（`setHookTrusted`）まで行える。Claude Codeは一覧だけで信頼状態そのものを返す経路が無い。

一覧を取るときはワークスペースフォルダを明示的に渡す。渡さないと単発起動時のセッション既定に委ねる形になり、実際に効いているhookと食い違う。

### skills

skillはモデルへ渡す指示（プロンプト）そのもの。hooksと同じくリポジトリ内で定義されたものはcloneしただけで効くため、**どこ由来かを必ず示す**方針。

**Codex**: `skills/list` が `scope` を返す。

| scope | 置き場所 |
| --- | --- |
| `user` | `~/.codex/skills/` |
| `repo` | cwd配下の `.codex/skills/` |
| `system` | CLI同梱（`~/.codex/skills/.system/`） |
| `admin` | 組織管理者配布（この環境に対象が無く未実測） |

有効/無効の書き込みは `skills/config/write` で、選択子には **`path` を渡す**。`name` は同名skillが複数scopeに存在しうるため使わない。書き込むと `config.toml` に `[[skills.config]]` が実際に追記される（実測）。

**Claude Code**: 一覧に相当する専用の要求が無い。`skills_list` / `list_skills` / `get_skills` / `skill_list` / `skills` の5候補を総当たりしたが、すべて `Unsupported control request subtype` で拒否された。

実在するのは `reload_skills` だけで、応答は `{skills: [{name, description, argumentHint}]}`。

- **`enabled` フィールドが無い**。切替の候補（`skill_toggle` / `set_skill_enabled` / `toggle_skill` / `skill_config`）もすべて拒否される。有効/無効を切り替える経路も判別する経路も存在しない
- **出どころを示す専用フィールドも無い**。`description` に整形用の注記が付くだけ（ユーザー定義は末尾に ` (user)`、プロジェクト定義は ` (project)`、プラグイン由来は `name` が `<pluginId>:<skillName>` になり `description` の先頭に `(<pluginId>) ` が付く）。CLI同梱skillにはどちらも付かない

この注記は**CLIの表示用整形であり正式なAPIフィールドではない**ため、判別できなかったものは安全側の `unknown` に倒し、画面には推測であることを注記する。

### skillsの読み直しはセッション単位

`reload_skills` を送っても、**送った先のプロセスの一覧しか更新されない**（プロセスごとにディスクを独立に読むため）。設定パネルが使う単発プロセスへ送っても、既に開いている会話のプロセスには何も起きない。

そのため2段構えにしてある。

1. `ClaudeStreamSession.reloadSkills()` — 会話中のそのプロセス自身へ送る
2. `ClaudeChatViewManager.reloadSkillsForOpenSessions()` — 開いている会話それぞれに対して呼び、結果を会話に1行残す（`設定 ・ skillsを読み直しました（N件）`）

実測では1回の `reload_skills` に対し `commands_changed` 通知が2回・応答が1回、順不同で届く。通知は既存の経路でそのままスラッシュコマンドの候補へ反映されるため、専用の配線は要らなかった。

### apps は読み取りのみ

`app/installed` + `app/read` で一覧を取るが、書き込みは行わない。`config/value/write` だけで反映されるかを確認できておらず、確証の無い書き込みは実装しない方針のため。

### 設定インポート

他エージェント（Codex / Gemini）のローカル設定をCLIへ取り込む。`externalAgentConfig/detect` で候補を検出し、`runImport` で実行する。

検出時はワークスペースフォルダを明示的に渡す（hooks / skills と同じ理由）。取り込み元はCodexまたはGemini固定で、**そのCLI自身をソースにはできない**。

Claude Code側は `/import` を発言として送る形（専用の制御要求が無いため）。応答はJSONではないので機械的にはパースせず、会話にそのまま残す。

## 実装詳細

### 「0件」と「取得できなかった」を型で区別する

`McpServersSnapshot` は `{ok: true, servers}` か `{ok: false, reason}`。空配列（未設定）と取得失敗は画面上も表示を分ける。

同じ形を `SkillsSnapshot`（`{ok: true, skills, warnings}` / `{ok: false, reason}`）にも使っている。

### 名前・説明は必ず `textContent` でDOMへ入れる

skillの名前や説明はリポジトリ由来の文字列。HTMLとして解釈させない。

### 書き込み前の防御

`isValidSkillPath` で、書き込み先へ渡す前にパスを検証する。

### 単発プロセスで問い合わせる理由

設定パネルは会話を開いていなくても使える必要がある。`ClaudeMcpProbe` / `ClaudeHooksProbe` / `ClaudeSkillsProbe` はいずれも `claude --print --input-format stream-json --output-format stream-json --verbose` の単発起動で問い合わせる。

### 自動購読はしない

`skills/changed` 通知はスキーマに存在するが購読していない。既存のhooks / MCPの一覧も自動購読しておらず、パネルを開く・`refresh()` のタイミングで読み直す設計に合わせてある。

## 関連

- 主な実装: `src/provider/mcpServers.ts`、`src/provider/skills.ts`、`src/codex/mcpStatus.ts`、`src/codex/skillsStatus.ts`、`src/codex/hooksStatus.ts`、`src/claude/control.ts`、`src/claude/mcpProbe.ts`、`src/claude/hooksProbe.ts`、`src/claude/skillsProbe.ts`、`src/claude/skillsList.ts`、`src/view/settingsProvider.ts`、`src/view/controlPanelView.ts`
- 次に読む: [機能09-ループとゴール駆動](機能09-ループとゴール駆動)
