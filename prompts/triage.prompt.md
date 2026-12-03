---
mode: ask
description: 低消耗 C#/.NET 障害調査與影響範圍評估
---
請針對我提供的現象／Stack Trace 進行最小範圍分析（Ask Mode，不改檔、不掃全庫）：

1. 僅根據我提供的 `#file`、錯誤堆疊與必要符號定義追蹤，先不要大範圍掃描整個 Solution。
2. 列出最可能的 1～2 個根因位置（精確到 `檔案路徑:行號`）。
3. 針對 .NET 常見盲點做一句話快檢：
   - DI 生命週期（Singleton 誤注入 Scoped / DbContext 並發衝突）
   - Async/Await（Deadlock、未 await、`CancellationToken`）
   - EF Core / SQL（追蹤狀態、Transaction 邊界、N+1、Null）
   - 時區（JST/UTC）與數值精度（`decimal`）
4. 若資訊不足，明確告訴我還需要我附上哪 1～2 個檔案（例如 `Program.cs` 或特定 Service）。
