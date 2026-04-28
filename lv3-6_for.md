```mermaid
flowchart TD
    Start([開始]) --> Gen["乱数リスト生成 (5,000万個)<br/>1～1000の範囲"]
    Gen --> TimerStart["処理開始時間の記録"]
    
    subgraph Iteration [一括スキャン]
        direction TB
        Loop1[for each item : list] --> Judge7{7 or 777 を含む?}
        Judge7 -- Yes --> IncCount[count7 / count777 を加算]
        IncCount --> Loop1
    end

    subgraph Search [欠番と初登場順の特定]
        direction TB
        SetConv[HashSetへ一括変換] --> CheckMissing[1～1000の欠番を確認]
        CheckMissing --> FindLast["再度リストを走査し<br/>最後の初登場数を特定"]
    end

    subgraph Stats [出現回数の集計]
        direction TB
        FreqMap[LinkedHashMapで<br/>各数値の個数をカウント] --> FindMax[最大出現数を特定]
    end

    Iteration --> Search
    Search --> Stats
    Stats --> Output[/*結果出力<br/>lucky / 未生成 / 最頻値など*/]
    Output --> TimerEnd["処理時間を表示"]
    TimerEnd --> End([終了])
```