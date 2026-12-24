# 專案規則：貼紙字模查詢

- 這個儲存庫是公開的。客戶資料、圖片和 App 密碼不可以用未加密的方式提交，也不要寫進提交訊息或 Pull Request。
- `index.html`、`data.enc` 由 `tools/build.mjs` 產生，不要直接改。做法見 `README.md`。
- 提交前執行 `node tests/check.mjs`，通過才推送。
- 介面文字、註解、文件使用繁體中文。
