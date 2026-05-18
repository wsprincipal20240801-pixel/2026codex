# GEMINI.md

本檔案是 Gemini CLI 在此專案中的工作規則。之後在這個資料夾執行 `gemini` 時，請優先遵守這些說明。

## 專案用途

這個資料夾是 `2026codex` 工作區，主要用來整理 Codex Desktop、Gemini CLI、GitHub CLI、Node.js、uv、Skills、Plugins、MCP 與相關工具的安裝、檢查、設定筆記。

目前專案以 Markdown 文件為主：

- `README.md`：專案基本說明
- `00-環境建置.md`：基礎環境建置筆記
- `01.5-Codex必裝Skills與Plugins.md`：Codex 必裝 Skills 與 Plugins 檢查清單
- `docs/`：文件資料
- `src/`：未來可放程式或範例
- `tests/`：未來可放測試或驗證資料

## 語言與格式

- 預設使用繁體中文回答。
- 技術名詞、指令、檔名、套件名稱保留英文，例如 `git`, `gh`, `node`, `uv`, `gemini`, `npm`, `@google/gemini-cli`。
- 編輯 Markdown 時保持清楚的小標題、檢查清單與表格。
- 不要把終端輸出的亂碼直接寫回文件；如果讀到亂碼，先提醒可能是編碼問題。
- Windows 指令優先使用 PowerShell 範例。

## 工作原則

- 修改檔案前，先簡短說明要改什麼。
- 不要刪除或覆蓋使用者既有內容，除非使用者明確要求。
- 不要自動執行破壞性指令，例如刪除資料夾、重設 Git、清空設定。
- 安裝套件、登入帳號、修改 PATH、修改 PowerShell 執行原則等動作，需先清楚說明目的。
- 若需要網路、登入、瀏覽器授權或系統權限，先告知使用者。
- 優先使用官方來源與官方套件名稱；避免安裝不明或相似名稱套件。

## 已知本機工具

這個工作區目前預期會使用下列工具：

```powershell
git --version
gh --version
node --version
npm --version
uv --version
gemini --version
```

官方 Gemini CLI 套件名稱是：

```powershell
npm install -g @google/gemini-cli
```

不要使用無官方前綴的可疑套件名稱。

## GitHub 與帳號

- GitHub CLI 使用 `gh auth status` 檢查登入。
- 不要在文件中寫入 token、API key、密碼或 OAuth 憑證。
- 若需要使用 GitHub repo、issue、PR，先確認目前是否已登入。

## 建議回應方式

當使用者要求「檢查」時，請輸出：

1. 已完成項目
2. 缺少或異常項目
3. 建議下一步
4. 需要使用者手動處理的部分

當使用者要求「安裝/設定」時，請：

1. 先確認目前狀態
2. 使用官方安裝方式
3. 安裝後驗證版本
4. 說明是否需要重開終端或重新登入

## 常用任務範例

可以協助使用者執行這些工作：

- 整理 Markdown 筆記
- 把安裝步驟轉成檢查清單
- 檢查工具是否已安裝
- 檢查 GitHub CLI 登入狀態
- 產生 `README.md`、`AGENTS.md`、`GEMINI.md`
- 協助撰寫 Codex / Gemini / MCP 使用教學
- 協助建立簡單的 `src/` 與 `tests/` 範例

## 安全注意事項

- 不要輸出或保存任何機密資訊。
- 不要把使用者帳號、token 或本機敏感路徑寫入公開文件。
- 任何需要管理員權限或會修改系統設定的步驟，都要先說明影響。
