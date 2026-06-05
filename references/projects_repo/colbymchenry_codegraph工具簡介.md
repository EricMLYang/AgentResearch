# colbymchenry/codegraph 工具簡介

`colbymchenry/codegraph` 是一個開源的本地端程式碼知識圖譜（Knowledge Graph）構建工具，專為 AI 程式碼助手（如 Claude Code、Cursor、Gemini 等）設計。它透過 Model Context Protocol (MCP) 架構，為 AI Agent 提供精確的程式碼拓撲結構，解決傳統 AI 探索大型專案時 Token 消耗過高、工具調用頻繁（探索稅）的痛點。

---

## 核心工作原理

1. **100% 本地解析（Local Parsing）：**
   利用 `tree-sitter` 解析專案原始碼的抽象語法樹（AST），精確提取符號（如函數、類別、方法）作為**節點（Nodes）**，並將它們之間的關係（如調用、導入、繼承）定義為**邊（Edges）**。
2. **結構化存儲：**
   將提取出的圖譜結構存入專案本地的 SQLite 數據庫（`.codegraph/codegraph.db`），並啟用 FTS5 進行全文檢索。
3. **MCP 伺服器架構：**
   作為 MCP 伺服器運行，AI Agent 可透過結構化查詢（而非盲目 `grep` 或逐一讀取檔案）直接獲取程式碼脈絡。

---

## 主要功能與優勢

* **降低 Token 成本與時間：** 官方數據指出，它能減少平均 **92%** 的工具調用次數（Tool Calls），節省 **35% - 40%** 的 Token 開銷，並提升 **70%** 的程式碼探索速度。
* **精確的影響分析（Impact Analysis）：** 傳統向量檢索（Vector Search）僅能依賴語義相似度；`codegraph` 則能明確提供 Caller（調用者）與 Callee（被調用者）的確定性拓撲鏈，幫助 AI 評估修改程式碼後的「影響半徑（Impact Radius）」。
* **原生增量同步：** 內建檔案監控機制（如 FSEvents, inotify），在檔案變更時透過防抖（Debounce）機制自動於背景更新圖譜，確保 AI 獲取最新的專案架構。
* **跨語言與框架支援：** 支援 TypeScript、Python、Go、Rust、Java、C++ 等 20 多種主流語言，並對 13 種常見框架具備路由感知能力。

---

## 與常見 IDE（如 Cursor）內建索引的差異

| 特性 | Cursor 內建索引 | Codegraph (MCP) |
| :--- | :--- | :--- |
| **技術原理** | 向量語義檢索（Embeddings） + 基礎符號表 | 確定性的 AST 語法樹知識圖譜 |
| **核心優勢** | 擅長模糊概念搜尋與跨檔案上下文關聯 | 擅長精確調用鏈追蹤與影響半徑分析 |
| **生態定位** | 綁定 Cursor IDE（封閉生態） | 獨立運行，支援任何 MCP 客戶端（如 Claude Code） |
| **自動化整合** | 無法在無 GUI 的 CI/CD 環境運行 | 支援 CLI（如 `codegraph affected`），可整合至流水線 |

---

## 適用場景

1. **大型或遺留專案（Legacy Codebase）：** 專案規模龐大時，預索引圖譜可大幅降低 AI 進入專案的引導成本。
2. **終端機 AI Agent 工作流：** 配合 Claude Code 等新一代 CLI Agent，作為統一的「程式碼脈絡基礎設施（Context Infrastructure）」。
3. **精確 CI/CD 測試：** 結合 `git diff` 使用 `codegraph affected` 指令，在流水線上精確分析本次變更影響了哪些測試檔案，實現精準測試。