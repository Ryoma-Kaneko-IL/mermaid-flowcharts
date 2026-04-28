```mermaid
flowchart TD
    Start([開始]) --> GenList["乱数リストの生成 (10,000個)<br/>1～1000の範囲"]
    GenList --> StartTimer["処理開始時間を記録"]
    
    subgraph Analysis [Stream API]
        direction TB
        Collect["出現頻度マップ(frequencyMap)を作成<br/>groupingBy & counting"]
        
        Check7{7が含まれる?} -- Yes --> Print7[/*lucky seven!*/]
        Check7 -- No --> Missing
        Print7 --> Missing["未生成の数値(1～1000)を特定"]
        
        Missing --> LastOne["初登場が最も遅かった数を確認"]
        LastOne --> MaxCount["最頻値(最も多く出た数)を特定"]
        MaxCount --> SuperLucky["777の出現回数分<br/>super lucky!!! を表示"]
    end
    
    SuperLucky --> EndTimer["終了時間を記録・処理時間を出力"]
    EndTimer --> End([終了])
```