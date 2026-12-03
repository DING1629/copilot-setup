---
applyTo: "**/*.cs"
---
# C# / .NET 10 開發與維護規範

## 1. 改動最小化（大型既有系統保護）
- 只改動與本次需求／障害直接相關的邏輯，**禁止順手把未觸及的舊語法重構成新語法**（例如不要無故將整個檔改寫成 Primary Constructor、File-scoped Namespace 或 Collection Expression），保持 Git Diff 乾淨好審查。
- 新增註解（`/// <summary>` 與業務原因說明）使用**日語**，僅解釋「為什麼（業務意圖／制約）」，不寫重複程式碼字面意義的廢話註解。

## 2. 必檢高風險點（發現時用一行指出）
- **DB／EF Core／Dapper**：留意 N+1 查詢、唯讀查詢是否缺少 `AsNoTracking()`、Transaction 邊界（`TransactionScope` / `BeginTransactionAsync`）與並發樂觀鎖。
- **非同步與資源釋放**：檢查 `async`/`await` 是否遺漏 `CancellationToken` 傳遞、禁止 `.Result`/`.Wait()` 造成 Deadlock、`IDisposable`/`IAsyncDisposable` 正確使用 `using`。
- **數值／日期／Null**：金額與精確計算一律用 `decimal`（禁用 `double`/`float`）；時區留意 JST/UTC 轉換（優先 `DateTimeOffset` 或依專案既有 `TimeProvider`）；注意 Nullable 與空集合邊界。

## 3. 精簡編譯檢查（省 Token 輸出）
- 單一專案驗證編譯時使用：`dotnet build <Target.csproj> --no-restore --nologo -v q`
