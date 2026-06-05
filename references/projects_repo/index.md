# 參考 Repo 索引（references/projects_repo）

> 本目錄存放研究 / 對照用的參考 repo。
> 實際 clone 下來的 repo 內容會被 `.gitignore` 忽略（不進版控），**僅保留本索引與 `.gitignore`**。
> 此索引記錄每個參考 repo 的網址、概況與測試狀態，方便日後重新取得與回顧。

## 使用方式

1. clone 參考 repo 到本目錄：在此目錄執行 `git clone <url>`，clone 出的內容不會進版控。
2. 每新增一個 repo，於下方表格補一筆紀錄（名稱 / 網址 / 概況 / 測試狀態）。
3. 不再參考的 repo 可直接刪除本地目錄，並於表格標記為「已封存」。

## Repo 一覽

| Repo | 網址 | 概況 | 技術棧 | 測試狀態 |
|------|------|------|--------|---------|
| codegraph | https://github.com/colbymchenry/codegraph | 預先索引的程式碼知識圖譜工具，作為 MCP server 供 Claude Code / Cursor 等 AI agent 直接做語意查詢，取代昂貴的檔案掃描（官方稱省約 35% 成本、減少約 70% tool calls）；支援 20+ 語言全文搜尋、呼叫圖譜、影響範圍追蹤、框架路由偵測，100% 本機執行。 | TypeScript + Node.js + SQLite（本機，MCP） | 測試中 |
