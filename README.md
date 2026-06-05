# AgentResearch — Agent 架構研究（以撰寫論文為目標）

**主題**：AI Agent 架構 — context engineering、記憶體資料結構、Vector vs GraphRAG 基準測試、混合控制 / 狀態機治理、pipeline 治理與 PromptOps。

- **Thesis**：_TODO（先在 `manuscript/outline.md` 定 thesis 與 contributions）_
- **目標 venue / deadline**：_TODO_

## 目錄結構

```
AgentResearch/
├── references/                  ① 外部原始素材
│   ├── paper/                   參考論文 PDF（4 主題）+ index.md
│   └── projects_repo/           參考 repo（內容 ignore，留 index.md）
│
├── notes/                       ② 自己消化的整理
│   ├── literature/              文獻筆記，檔名 = citation key
│   └── synthesis/               跨文獻綜述、找研究缺口（gap）
│
├── manuscript/                  ③ 論文本體（Markdown，可後轉 LaTeX）
│   ├── outline.md               大綱 / 論點地圖 ← 先填這頁
│   ├── sections/                00-abstract … 06-conclusion
│   ├── figures/  tables/        圖、表
│   ├── references.bib           BibTeX
│   └── drafts/                  整稿 / 投稿快照
│
└── experiments/                 ④ 實驗 / benchmark，每個實驗一夾，對應論文 claim
```

## 工作流（以 citation key 為主軸）

一把鑰匙串起素材 → 筆記 → 引用：論文 PDF 放 `references/paper/` 並在 `references.bib` 給一個 key（如 `wang2024memory`）→ 筆記寫進 `notes/literature/<key>.md` → 論文與實驗都引用同一個 key。
