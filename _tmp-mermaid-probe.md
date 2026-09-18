# probe2

## P1 現状（subgraph起点のエッジ）
```mermaid
flowchart LR
    subgraph BOARD["セッション統括（このPCの全VSCodeウィンドウ横断）"]
        C1["承認待ち<br/>人の操作を待っている"]
        C2["実行中<br/>応答中"]
        C3["バックグラウンド実行中"]
        C4["待機中<br/>手が空いている"]
    end
    OPS["カードから直接できること<br/>開く / 中断 / ループの一時停止と再開 / 指示を送る<br/>承認待ちの中身を読んで、その場で承認・拒否<br/>直近のやり取りを読む"]
    BOARD --> OPS
```

## P2 subgraphをやめる
```mermaid
flowchart TB
    B["セッション統括<br/>このPCの全VSCodeウィンドウ横断"]
    B --> C1["承認待ち<br/>人の操作を待っている"]
    B --> C2["実行中<br/>応答中"]
    B --> C3["バックグラウンド実行中"]
    B --> C4["待機中<br/>手が空いている"]
    C1 --> OPS["カードから直接できること<br/>開く / 中断 / ループの一時停止と再開 / 指示を送る<br/>承認待ちの中身を読んで、その場で承認・拒否<br/>直近のやり取りを読む"]
    C2 --> OPS
    C3 --> OPS
    C4 --> OPS
```

## P3 subgraph残しノード起点
```mermaid
flowchart LR
    subgraph BOARD["セッション統括（このPCの全VSCodeウィンドウ横断）"]
        C1["承認待ち"]
        C2["実行中"]
        C3["バックグラウンド実行中"]
        C4["待機中"]
    end
    C1 --> OPS["カードから直接できること"]
    C2 --> OPS
    C3 --> OPS
    C4 --> OPS
```
