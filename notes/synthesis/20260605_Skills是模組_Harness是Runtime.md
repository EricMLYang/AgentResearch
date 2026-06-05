# Skills 是模組，Harness 是 Runtime：一個類比的誠實檢驗

> 延伸自 [[20260529_研究領域的結構理解]] 的「LLM 作為語義化作業系統」框架。
> 這篇處理一個更具體的問題：能不能把 Skills 理解成程式裡的套件/模組？

## 起點：一個直覺的類比

如果把 Agentic AI 用軟體系統來類比，很自然會想到這組對應：

- LLM ≈ CPU（處理核心）
- Harness（agent 執行環境）≈ 編譯器
- Skills ≈ 各種套件 / 模組

問題是：這個類比有道理，還是只是聽起來順？以下誠實拆開。

---

## 結論先講

這個類比**大致成立，而且有生產力**——不是「知道也不錯」的冷知識，而是能換成實際設計準則的思維工具。

但有一個關鍵錯位：**「Harness ≈ 編譯器」是錯的**，應該修正成「OS / runtime / linker-loader」。修正後，整套思維反而更好用。

---

## 哪裡站得住：Skills ≈ 套件/模組（最強的一環）

這部分幾乎是直接對應，不是牽強比喻：

| 程式世界 | Skill 世界 |
|---|---|
| `package.json` / export 簽名 | SKILL.md frontmatter 的 `name` + `description` + `trigger` |
| 模組本體（implementation） | SKILL.md 內文 |
| lazy import / code splitting | skill 只在 trigger 命中才載入（`_index.yaml` 就是這個機制） |
| 依賴 stdlib / runtime API | skill 依賴 tools（讀檔、git、bash） |
| 套件 registry / FFI | MCP |
| 模組組合 / Unix pipe | 鏈式觸發（如 `push all → commits-digest`） |

所以「skills 是模組」這句話本身**站得住**。

---

## 哪裡站不住：Harness 不是編譯器

編譯器的本質是**事前、靜態、確定性的翻譯**（高階碼 → 機器碼，在執行前就完成）。

但 agent harness 做的事是**執行期的迴圈調度**：把 context 餵給模型 → 解析 tool call → 執行工具 → 把結果再餵回模型。這是 runtime，不是 compile time。

更精確的對應應該是：

- LLM ≈ CPU（但是**隨機性**的處理器——這點後面會說明為什麼致命）
- Context window ≈ RAM / 暫存器
- **Harness ≈ OS + runtime loop + linker/loader**（管記憶體、排程、把模組載進來、組 prompt = linking）
- Tools ≈ syscall / 標準函式庫
- Skill 的 description ≈ 模組標頭（loader 只讀這段就決定要不要載入）

唯一勉強像「編譯」的，是 harness 把 user request + skills + context **組裝成一個 prompt** 的那一步——但那比較像 linking/loading，不是 compiling。

---

## 最關鍵的反駁：有一個差異「不可轉移」

這是整個類比最該誠實面對的地方，也是最有價值的洞見：

> **套件的載入與呼叫是確定性的；skill 的載入與執行是機率性的。**

- 程式裡 `import` 解析成功，函式就**一定**會被正確呼叫。
- Skill 就算 trigger 命中、被載入了，LLM **仍然可能部分忽略或誤用**它。它的「介面契約」是散文，不是型別，**沒有編譯器在上線前幫你擋錯**。
- 而且 trigger 命中本身是**語義檢索/排序**問題（像搜尋/推薦），不是符號解析。這在靜態連結裡根本沒有對應物。

所以：軟體工程那套（介面/實作分離、低耦合、DRY、版本管理）**可以借**；但「確定性、編譯期安全」這層**借不到**。而這層的缺席，正好標出了 skill 設計裡真正需要原創解法、無法從軟體工程抄來的部分。

---

## 對未來開發 Skills 的具體幫助

不是空談，是能直接換成設計準則：

1. **把 description 當成 public API contract。** 內文（implementation）隨便改沒關係，但 description / trigger 是 loader 唯一讀的東西——要精準、正交、穩定。改 trigger 等於 breaking change。

2. **trigger 正交 = 避免符號衝突。** trigger 重疊會導致 dispatcher（LLM）無法決定載哪個，等於 namespace collision。這正是多個職責重疊的 skill 該被重新設計的根本原因——重設計時第一原則就是讓觸發條件互斥。

3. **Context budget = bundle size budget。** 每載入一個 skill 都吃 context token，所以「常駐索引極小、深層內容 lazy load」不是風格問題，是 tree-shaking。

4. **單一職責 / 高內聚。** 想做所有事的 skill = god module，會同時觸發失準又難維護。按責任拆。

5. **用 examples 補上失去的編譯器。** 因為沒有 compile-time 檢查，`examples/` 就是測試套件 / golden case——它在 skill 世界的權重比在一般軟體裡**更高**，因為它是唯一的安全網。

6. **共用邏輯抽成 shared lib。** `.ai/knowledge/standards/`、`.ai/interfaces/` 就是這個角色——類比反過來驗證了這個結構是對的。

---

## 一句話收束

「skills 是模組」站得住且好用；「harness 是編譯器」要改成「runtime / OS」；而真正值得記住的，不是類比成立的部分，是它**不成立的那一塊**——機率性、無編譯期保證的 dispatch——因為那正是 skill 工程跟軟體工程分家、需要原創解法的地方。
