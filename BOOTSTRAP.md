# Windows VS Code Copilot 一鍵初始化／還原指令

## 模式 A：執行安裝（預設）
當我要求「執行安裝」時，請依序執行以下步驟（**不要修改或覆蓋任何既有設定**）：

1. 取得當前工作區（即本 `BOOTSTRAP.md` 所在資料夾）的完整 Windows 絕對路徑，記為 `<KIT_PATH>`。
2. 定位 Windows 版 VS Code User `settings.json`：
   - `%APPDATA%\Code\User\settings.json`
3. **先建立備份**：若原檔存在，完整複製備份為同目錄的 `settings.json.bak`；若不存在則建立 `{}`。
4. **安全合併 JSONC（保留所有原有設定與註解）**，僅新增或合併以下鍵值（Windows 路徑請正確使用雙反斜線 `\\`）：
   ```jsonc
   "chat.instructionsFilesLocations": {
     "<KIT_PATH>\\instructions": true,
     ".copilot-local/instructions": true
   },
   "chat.promptFilesLocations": {
     "<KIT_PATH>\\prompts": true,
     ".copilot-local/prompts": true
   },
   "chat.agentFilesLocations": {
     "<KIT_PATH>\\agents": true
   },
   "github.copilot.nextEditSuggestions.enabled": true,
   "chat.agent.maxRequests": 15,
   "search.exclude": {
     "**/bin": true,
     "**/obj": true
   }
   ```
   - 若原本的 `settings.json` 已存在上述物件鍵（如 `search.exclude` 或 `chat.instructionsFilesLocations`），**只合併新增項目**，嚴禁刪除原有鍵值。
5. 檢查更新後的 JSONC 語法無誤，並簡短回報：
   - 實際寫入的 `<KIT_PATH>`
   - 已註冊的 instructions / prompts / agents 清單
   - 提醒我執行 `Ctrl+Shift+P` → `Developer: Reload Window`。

---

## 模式 B：執行還原（離場清理用）
當我明確要求「執行還原」時：
1. 讀取 `%APPDATA%\Code\User\settings.json`。
2. 僅移除指向 `<KIT_PATH>` 與 `.copilot-local` 的項目（保留客戶電腦原本的其他設定與註解）。
3. 回報已移除的項目，並提醒我手動刪除本機 `.copilot-kit` 資料夾與專案內的 `.copilot-local` 資料夾。
