# 實驗（experiments）

每個實驗一個資料夾，建議結構：

```
<exp-name>/
├── README.md     # 目的、對應論文哪個 claim / 圖表、怎麼跑、結論
├── config/       # 參數 / 設定
├── src/          # 程式
└── results/      # 小型結果（圖表、數據摘要）可進版控
```

原則：
- 每個 `results/` 都要能對回 `manuscript/` 的某張圖或某個數字。
- 原始 / 大型資料、模型權重、cache 由 `.gitignore` 忽略（見本目錄 `.gitignore`）。
- 第一個 benchmark 候選：Vector vs GraphRAG（對應 references/paper 主題三）。
