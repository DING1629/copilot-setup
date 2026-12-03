# my-copilot-kit（Windows / C# .NET 10 / 省 Token 版）

專為**客戶電腦（Windows + VS Code 內建 GitHub Copilot）**設計的「零污染客戶 Git」個人 Copilot 配置工具包。

> ⚠️ **合規鐵律（單向流動）**：本 Repo 只存放通用規則與模板，從個人 Git **單向拉取**到客戶電腦使用；嚴禁將客戶專案產出的 `.copilot-local/` 或任何業務程式碼、DB Schema 推回個人 Git。

---

## 目錄結構

```text
my-copilot-kit/
├── README.md                               # 本說明檔
├── BOOTSTRAP.md                            # 給 Copilot 一鍵註冊本機 Windows User 設定的 Prompt
├── instructions/
│   ├── token-saver.instructions.md         # 全域省 Token 規則＋日語註解規範＋自動生成檔黑名單
│   ├── csharp-dotnet10.instructions.md     # 僅編輯 .cs 時載入：.NET 10 業務檢查點與最小改動規範
│   └── csharp-tests.instructions.md        # 僅編輯測試檔時載入：精準單測指令（降噪省 Token）
├── agents/
│   └── investigator.agent.md               # 唯讀探路 Agent（呼叫鏈追蹤＋20行交接摘要）
└── prompts/
    ├── init-project-map.prompt.md          # 在客戶專案打 /init-project-map 一鍵建立無痕架構地圖
    └── triage.prompt.md                    # 在客戶專案打 /triage 低消耗 .NET 障害調査
```

---

## 客戶電腦 3 分鐘上手步驟

### 1. 拉取本工具包到個人本機目錄（勿放進客戶專案內）
```powershell
git clone https://github.com/DING1629/copilot-setup.git "$env:USERPROFILE\.copilot-kit"
```
*(若不方便 clone，也可直接下載 ZIP 解壓到 `C:\Users\<你的帳號>\.copilot-kit`)*

### 2. 一鍵註冊到 VS Code User 設定（不碰客戶專案）
1. 用 VS Code 開啟 `C:\Users\<你的帳號>\.copilot-kit`。
2. 開啟 Copilot Chat → 切換為 **Agent Mode** ＋ **DeepSeek V4.1 Flash**（或其他低消耗模型）。
3. 輸入：
   > `請嚴格依照 #file:BOOTSTRAP.md 執行安裝`
4. 完成後按 `Ctrl+Shift+P` 執行 **`Developer: Reload Window`**。

### 3. 打開客戶的 .NET 專案，建立無痕專案地圖
1. 用 VS Code 開啟客戶的 C# / .NET 10 專案。
2. 開啟 Copilot Chat → 選 **DeepSeek V4.1 Flash** → 輸入 **`/init-project-map`**。
3. Copilot 會自動把 `.copilot-local/` 寫入 `.git/info/exclude`（不動 `.gitignore`），並掃描 `.sln`/`.slnx`/`.csproj` 產出 100 行以內的精簡地圖。

---

## 日常最省 Token 工作流

1. **簡單局部改寫**：優先靠免費的 **Inline Completions + Next Edit Suggestions (NES)**。
2. **障害調査／追呼叫鏈**：開新 Chat → 選 **Investigator Agent + DeepSeek V4.1 Flash** → 跑 `/triage`，取得「20 行交接摘要」。
3. **實際改碼**：**另開一個全新 Chat**（丟掉探路時的髒 Context）→ 只貼「20 行交接摘要」＋ `#file` 指定要改的 2～3 個檔案。
   - 一般修改：用 **DeepSeek V4.1 Flash**（Edit / Agent Mode）。
   - 高風險核心改動／複雜根因：切 **Claude Sonnet/Opus 或 GPT 旗艦** 一次定案。
4. **更新規則**：在自己電腦更新本 Repo 並 `git push`；客戶電腦只要到 `C:\Users\<帳號>\.copilot-kit` 執行 `git pull` 即同步生效。

---

## 離場／還機乾淨移除
打開 `C:\Users\<帳號>\.copilot-kit`，在 Copilot Chat 輸入：
> `請嚴格依照 #file:BOOTSTRAP.md 執行還原`
之後手動刪除 `C:\Users\<帳號>\.copilot-kit` 與客戶專案內的 `.copilot-local` 資料夾即可。
