# 機能13 チームモードとGit連携

**ひとことで言うと**: タスクへ「会社の役割」を割り当てる仕組み、GitHub / GitLabへのPR・MR作成、runの上に置く「プログラム」、そして中断からの復元。

対象は `main` の `42a0711`（2026-09-18）。

![PR/MRの2層構造](images/f13-pr-layers.png)

*図: タスクブランチ → 統合ブランチ → mainの2層と、PR/MRを作る順序。*

## 何ができるか

| コマンド | 内容 |
| --- | --- |
| `agent.workflows.team` | チームモードでワークフローを生成 |
| `agent.workflows.runProgram` | プログラム（複数runの束）を実行 |
| `agent.workflows.stopProgram` | プログラムを停止 |

## チームモード

### 何を足したのか

**新しいサブシステムではなく、既存のワークフロー実行の拡張**。足したのは2つだけ。

1. タスクへ「会社の役割」を表す `role` フィールド。役割から `model` / `effort` の既定値を引く
2. メッセージングが運べない分量・寿命の情報をセッション間で受け渡す一時ファイル領域

ワークフローの実行経路（実行エンジン・依存関係・承認・マージ）自体は変えていない。

役割の語彙は固定10種。

`orchestrator` / `manager` / `em` / `architect` / `designer` / `implementer` / `reviewer` / `tester` / `writer` / `researcher`

自由文字列を許さないのは、役割がプリセットの参照キーであり、**綴り違いを黙って受け入れると意図しないモデル・effortで走ってしまう**ため。

### 役割は権限に触れない

役割はまず `RoleTier`（`light` / `standard` / `deep` / `escalation`）という抽象へ寄せ、プロバイダごとのモデルとeffortの対応表で解決する。

| Tier | 役割 |
| --- | --- |
| `deep` | `orchestrator` / `manager` / `em` / `architect` / `designer` |
| `standard` | `writer` / `researcher` |
| `light` | `implementer` / `reviewer` / `tester` |

**`approvalMode` / `sandbox` / `autoApprove` はここでは一切決めない**。実効権限を決めるのは従来どおりクランプだけ。役割から権限まで引けるようにすると、エージェントが生成しうるYAMLが役割名の指定だけで実効権限を動かせる経路になるため、意図的に外してある。

同じ理由で、実行中に定義へタスクを足す道具（`add_task`）からは `autoApprove` / `allow` / `sandbox` / `approvalMode` を指定できないが、`role` は指定できる（決まるのは `model` / `effort` の既定値だけなので条件に当たらない）。

### `escalation` 段はどの役割の既定にもならない

`escalation`（Codex: `gpt-5.6-sol` / Claude Code: `fable`）を指す役割は無い。到達できるのはタスクの `model` を明示指定する経路だけ。

「詰まったときだけ使う」という運用方針を、**既定値からは構造的に到達できない**という形で担保している。分解セッションへは「詰まりそうなタスクに限りこのモデルを明示してよい」と伝える。

### 適用の優先順位

タスクが `role` を書かなければ `defaults.role` を継ぐ（未指定なら役割なし）。`role` から引いた `model` / `effort` はあくまで既定値で、タスクが明示していればそちらが勝つ。

未知の `role` 値は「役割なし」へ倒し、指定できる値の一覧を添えた警告を残す。エラーにしないのは、`provider` や `type` の未知値と同じ「既定へ倒して警告する」流儀に揃えるため。

### ファイル受け渡し

置き場は `.agents/handoff/runs/<runId>/<taskId>~<slug>.md`。メッセージの本文上限に収まらない・後から読み返したい情報（設計メモ、レビュー結果、共有コンテキスト）だけを残す領域で、**メッセージングの代わりではない**。

| 上限 | 値 |
| --- | --- |
| 1ファイルの本文 | 256KiB |
| 1run内のファイル数 | 100件 |

**区切り文字は `~`**。タスクIDもスラッグも `~` を許さないため、この1文字が現れる位置は組み立てで置いた1か所だけになり、分割が一意に決まる。当初は `-` で区切って「最後の `-` で割る」としていたが、`-` は両側の字種に含まれるため割り方が定まらず、`impl` + `design-memo` と `impl-design` + `memo` が同じファイル名になっていた。その結果、一覧が書いた本人と違うタスクIDを返し、「別タスクの名義を騙れない」保護も `-` を含むタスクIDが1つあれば破れていた。

### 名義と権限の守り方

- **書き込み先のタスクID部分は接続そのものから決める**。引数では受け取らないので、別タスクの名義を騙れない
- **削除できるのは自分が書いたものだけ**。オーケストレーターだけは例外（runの後片付けと、行き詰まったタスクの残骸の掃除を担うため）
- **一覧はガードに弾かれたことを「0件」と区別する**。見分けが付かないと、他のタスクが書いたはずのメモを探しているオーケストレーターが「無い」と判断して先へ進む
- 書き換える操作は成否を返す。失敗を握り潰すと「書き込みました」と応答した直後の読み取りが「ありません」になり、原因を追えない不整合になる
- 読んだ本文は無害化して囲ってから返す。受け渡しファイルの中身はエージェントが書いた自由記述で、上流の自由記述がそのまま下流のプロンプトへ入る経路にあたるため

### runが終わるとファイルは丸ごと消える

受け渡しの4ツールはMCPサーバ越しにしか使えず、サーバが閉じた時点でどのセッションからも到達できなくなる。「**到達できなくなったものを残さない**」という一点で消す位置が決まっている。

再開した2周目は受け渡し領域が空の状態から始まる。引き継ぎたい内容はオーケストレーターが自分の会話に持っている前提。

### 予約IDとの一致は大文字小文字を無視して見る

`_orchestrator` / `_integration` の判定を完全一致にすると、大小文字を区別しないファイルシステム（Windows・既定のmacOS）で `_Orchestrator` のタスクが同じ場所を指す。受け渡しファイルと統合worktreeの置き場をタスク側が名乗れてしまう。

## GitHub / GitLab連携

### ホストの判定

`git remote get-url origin` のホスト名で決める。`github.com` ならGitHub（`gh`）、ホスト名に `gitlab` を含めばGitLab（`glab`）。

自己ホストのGitHub Enterpriseなど名前から判定できないものは `agent.workflows.forge` で明示する。`none` ならPR/MRを作らない。**実行するコマンドの選択にあたるため machineスコープに固定**してあり、リポジトリの `.vscode/settings.json` からは変えられない。

### 2層で作る

| 層 | head | base | 本数 |
| --- | --- | --- | --- |
| タスク | タスクブランチ | 統合ブランチ | タスクごと |
| 統合 | 統合ブランチ | 実行開始時のHEADブランチ | runごと1本 |

`agent.workflows.pullRequest`（`none` / `integration` / `per-task`、既定 `per-task`）で層を選ぶ。

### 作る順序（3と4を入れ替えてはいけない）

1. タスクのコミットが揃った時点で、タスクブランチをpushする
2. 統合ブランチが未pushならpushする（baseが存在しないとPR/MRを作れない）
3. PR/MRを作る（base=統合ブランチ、head=タスクブランチ）
4. 統合worktreeでマージし、統合ブランチをpushする
5. Draft指定があれば、3で作ったPR/MRをreadyへ切り替える

先にマージしてしまうと、baseとheadの間に差分が無くなり作成に失敗する（GitHubは "No commits between" を返す）。4のpushによって、作ったPR/MRはホスト側でマージ済みとして扱われる。

3と4の間には、設定で有効にしたときだけレビュー段（`reviewTaskPullRequest`）が挟まる。指摘0件のときだけ4へ進み、指摘・壊れた応答・レビュー失敗ではマージを止める。

5を4の後に置くのは、「統合ブランチへ入るまではDraftのまま」という状態をホスト側でも読めるようにするため。統合層のPR/MRは逆に**最終マージの直前**にreadyへ切り替える（Draftのままではマージできないため）。

### Draft指定の実装差

| 手順 | GitHub | GitLab |
| --- | --- | --- |
| Draft作成 | `gh pr create --draft` | `glab api ... --field=draft=true` |
| ready化 | `gh pr ready <number>` | `glab mr update <number> --ready` |

GitLabのMR作成は `glab mr create` ではなくAPIへのPOSTを使っているため、Draft指定もAPIのフィールドで渡す。`--field=draft=true` は文字列 `"true"` ではなく真にJSON booleanとして送られる（`--raw-field` だと文字列のままでboolean検証に落ちる）。

ready化にはPR/MRの番号が要る。URLから番号を取り出せなかった場合はready化を飛ばして警告を残す。**Draftのまま残るほうが、誤った番号のPR/MRをreadyにするより害が小さい**。

### 統合ブランチpushの直列化

同じ段の複数タスクは並列に完了しうる。素朴に実装すると同じ統合worktreeの同じブランチへ複数タスクが同時にpushし、リモートが `! [remote rejected] ... (cannot lock ref ...)` で弾く。負けた側のタスクだけPR/MRの作成に進めず、タスクPRが欠落する（runは成功で終わるため気づきにくい）。そのため直列化とリトライを入れてある。

### 最終マージの決め方

`agent.workflows.finalMerge` で選ぶ。

| 値 | 動き |
| --- | --- |
| `auto` | PR/MRを作ってそのままマージする |
| `orchestrator`（既定） | オーケストレーターの判断でマージする。判断と理由は必ずワークフローViewの警告欄に残り、時間内に応答が無ければ自動的に `hold` |
| `confirm` | 人の承認を待ち、承認されたときだけマージする |
| `pr-only` | PR/MRを作った時点でrunを終え、mainへの書き込みは人が行う |

これもmachineスコープ固定。リポジトリ側の設定から緩められない。**MRの自己マージを禁じる運用規約を持つ組織では `pr-only` にする**。

## プログラム（runの束）

1 run = 1ワークフローで、runの上に層が無かった。複数のワークフローを波に分けて「波の内側は並列、波をまたぐと逐次」という進め方を表現できるようにしたもの。

```yaml
version: 1
name: 7ワークフロー・3波の運用

runs:
  - id: R1
    defPath: .agents/workflows/wf-a2.yaml
  - id: R2
    defPath: .agents/workflows/wf-e.yaml
    dependsOn: [R1]
```

**上位のオーケストレーターは置かない**。各runのオーケストレーターが自分のrunだけを見る構成のまま、runの起動順をプログラムが決める。

## 中断からの復元

ウィンドウのリロードやWSLの停止・再起動で実行が中断された後、条件を満たせば自動的に再開する（`agent.workflows.autoResume`、既定有効）。

対象外にするもの。

- 人が「全体停止」で止めた実行
- 他の理由で失敗しているタスクが混ざっている実行
- 危険な操作の確認が必要なタスクが混ざっている実行

再開の試行回数には上限がある（既定3回）。同じ実行がクラッシュと自動再開を繰り返し続けて壊れるのを防ぐため。上限に達したらワークフローViewにその旨を表示したまま自動再開をあきらめ、手動での再実行を待つ。

## 関連

- 主な実装: `src/orchestrator/rolePresets.ts`、`src/orchestrator/teamHandoff.ts`、`src/orchestrator/messaging.ts`、`src/orchestrator/forge.ts`、`src/orchestrator/program.ts`、`src/orchestrator/programState.ts`、`src/orchestrator/runStore.ts`
- 関連設定: [全設定一覧](全設定一覧) の「ワークフロー」
- 次に読む: [機能14-ForgeHub](機能14-ForgeHub)
