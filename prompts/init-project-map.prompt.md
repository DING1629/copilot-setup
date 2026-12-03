---
mode: agent
description: 為當前 .NET 專案建立「不污染 Git」的 100 行精簡架構地圖（省 Token 核心）
---
請為當前開啟的 C# / .NET 專案建立「無痕本地架構地圖」，供後續所有對話省去重複掃檔的 Token：

## 步驟 1：設定本機 Git 隱藏（嚴禁修改 `.gitignore`）
- 檢查專案根目錄的 `.git/info/exclude`。
- 若尚未包含 `.copilot-local/`，在檔案末尾新增一行 `.copilot-local/`。

## 步驟 2：極低消耗骨架掃描（禁止讀取業務 `.cs` 原始碼與自動生成檔）
- **只讀取頂層設定與方案檔**：`*.sln` 或 `*.slnx`、`global.json`、`Directory.Build.props`、`Directory.Packages.props`、主要 `*.csproj`（最多 5 個代表性專案）與 `README.md`（若有）。
- 嚴禁進入 `bin/`、`obj/`、`Migrations/` 或逐一讀取 Service/Controller 程式碼。

## 步驟 3：產出精簡專案地圖
建立 `.copilot-local/instructions/project-map.instructions.md`，開頭加上：
```markdown
---
applyTo: "**"
---
```
內容**嚴格控制在 100 行以內**，只包含：
1. **技術棧摘要**：.NET 版本、Web/Desktop 框架（ASP.NET Core / Blazor / WPF 等）、ORM（EF Core / Dapper）、DI／Log／Test 框架。
2. **Solution 專案地圖**（表格式或條列，每個專案 1 行說明職責，不展開細檔）。
3. **本專案精準建置與單測指令**（Windows PowerShell 格式，加上 `--no-restore --nologo -v minimal`）。
4. **應跳過的大型／自動生成目錄**（例如 `Migrations/*ModelSnapshot.cs`、特定 Generated 資料夾）。
5. **命名與日語註解慣例**（若從設定檔／`.editorconfig` 可見）。

## 步驟 4：驗證無痕
- 執行 `git status --short`，確認輸出中**完全沒有** `.copilot-local/` 或 `.gitignore` 變更。
- 簡短回報地圖行數與驗證結果。
