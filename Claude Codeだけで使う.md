# Claude Codeだけで使う

この拡張機能はCodexとClaude Codeの両方を扱えますが、**どちらか一方だけでも使えます。** ここではClaude Codeだけを使う場合の手順をまとめます。

Codexだけを使う場合は、下の内容を読み替えてください。CLIごとに何ができるかは [できること一覧](できること一覧) の対応表にあります（Claude Code側だけでできることには、TODO一覧・推定コストの表示・ファイルの巻き戻しなどがあります）。

## まず結論

- **Codex CLIは入れなくてかまいません。** 入れなくても拡張機能は動きます
- **Codexの導線（ボタンやステータスバー）は消えません。** 無効にする設定はありません。押さなければよいだけですが、目障りなものは下の手順で隠せます
- **セカンドオピニオンだけはCodexが要ります。** 相談先がCodexに固定されているためです

---

## 1. 導入

[環境構築](環境構築) のうち、Codexに関する部分を飛ばします。確認するのは次だけです。

```bash
code --version    # 1.90以降
node --version    # v20以降
npm --version
git --version
claude --version  # これが出ればOK
```

`codex --version` が `command not found` でも問題ありません。

**Codex CLIが無くてもエラーは出ません。** 拡張機能がCodexを探しに行くのは「Codexの会話を開こうとしたとき」だけで、VSCodeの起動時や普段の操作では探しません。

---

## 2. Codexの導線をどうするか

### ステータスバーの「Codex --」を消す

Codexを一度も使っていなくても、画面右下のステータスバーに `Codex --` と出ます。これは拡張機能の設定では消せませんが、**VSCodeの標準機能で隠せます。**

1. ステータスバーの空いているところを右クリック
2. 出てきた一覧の **「Codex 使用量」** のチェックを外す

メニューの見え方はVSCodeのバージョンによって多少違います。見当たらない場合は、`Codex --` は値が無いことを示しているだけなので、そのままにしておいても支障ありません。

### 履歴ビューのCodexボタン

履歴ビューのタイトルバーの `+` はCodex用、スパークル（きらきら）のアイコンがClaude Code用です。セッションがまだ無いときに出る案内にも「新しい会話（Codex）」が並びます。

**これらは消せません。** Claude Code側のアイコンだけを押してください。誤って押してしまった場合は、Codexが見つからない旨のエラーが出るだけで、壊れることはありません。

### 入力欄のセカンドオピニオンのボタン

後述のとおりセカンドオピニオンはCodexが要ります。使わないなら、入力欄のアイコン列から外せます。[設定](設定) の `agent.chat.composerButtons` へ、`secondOpinion` を除いた並びを書きます。

```json
{
  "agent.chat.composerButtons": [
    "attach",
    "loopToggle",
    "compact",
    "recap",
    "planToggle",
    "handoffToNewSession"
  ]
}
```

「…」メニューからは消えませんが、押す場所には出なくなります。

---

## 3. 設定でやること

触るのは `claude.` と `agent.` で始まる設定だけです。`codex.` で始まる設定は放っておいてかまいません。

**ただし2つだけ例外があります。**

| キー | なぜ見るのか |
| --- | --- |
| `codex.history.scope` | 名前は `codex.` で始まりますが、**履歴一覧そのものの設定**です。Claude Codeのセッションにも効きます |
| `codex.history.maxEntries` / `codex.history.groupBy` | 同上 |

### Codexが要る機能・要らない機能

| 機能 | Claude Codeだけで使えるか | 補足 |
| --- | --- | --- |
| チャット・履歴・分岐・圧縮・Plan mode | ○ | Codexは関係しません |
| ループ（回数と終了条件） | ○ | |
| ゴール駆動ループ | ○ | 達成の判定役は既定 `inherit`（会話と同じCLI）なのでClaude Codeで動きます |
| 一文からゴールの下書き | ○ | 準備役も既定 `inherit` です |
| ループのAdvisor | △ | **既定が `codex` 固定**です。下記の設定変更が要ります |
| セカンドオピニオン | × | **相談先がCodexに固定**されています |
| Forge Hub | ○ | `gh` / `glab` を使います。Codexは関係しません |
| ワークフロー | ○ | タスクごとに `provider: claude` を指定します |

### ループのAdvisorを使う場合

`agent.chat.loopAdvisor.provider` は既定が `codex` です。会話しているのがClaude Codeでも、Advisorだけは別のCLIを呼びます。Claude Codeで動かすには次を書きます。

```json
{
  "agent.chat.loopAdvisor.enabled": true,
  "agent.chat.loopAdvisor.provider": "claude"
}
```

`agent.chat.loopAdvisor.model` は既定の `auto` のままでかまいません（プロバイダに合わせて解決し、claudeなら `haiku` になります）。

### セカンドオピニオンについて

**この機能はCodex CLIが無いと使えません。** 相談先はCodexのセッションに固定されています（作業中のAIとは独立した相手であることが、この機能の前提のためです）。

- 使わない: 上の手順で入力欄のボタンから外します。押しても、Codexが見つからない旨のエラーが出るだけです
- 使いたい: Codex CLIを入れてログインします。**会話はこれまでどおりClaude Codeで進められます。** Codexは意見を聞くときだけ動きます

### ワークフロー

ワークフローのYAMLは、どのCLIで動かすかを書けます。`defaults.provider` に書けば全タスクへ効き、タスクごとに上書きもできます。

```yaml
version: 1
name: 例

defaults:
  provider: claude # ここをclaudeにする
  maxParallel: 3

tasks:
  - id: T1
    prompt: ...
```

省略するとCodexになります。詳しくは [ワークフロー](ワークフロー) を参照してください。

---

## 4. 別のPCへ移るとき

[設定の引き継ぎ](設定の引き継ぎ) と同じですが、移すのは `claude.` と `agent.` で始まる設定だけで足ります。`~/.codex` のコピーも要りません。

---

## よくある質問

**Codexを完全に消せませんか**

いまのところできません。プロバイダを無効にする設定を持っていないためです。ボタンとステータスバーは上の手順で目に入らなくできます。

**Codexのアイコンを間違えて押しました**

`codex` が見つからない旨のエラーが出て、会話は始まりません。同じエラーは繰り返しては出さないようになっています。何も壊れません。

**Codexを後から入れたくなったら**

Codex CLIを入れてログインするだけです。拡張機能側の設定変更は要りません。
