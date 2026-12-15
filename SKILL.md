---
name: ab-methodology
description: A/B 方法論：改 skill/SOP/記憶結構前後實測對比＋第三方模型交叉驗證的標準流程，防單執行者過度取捨。
version: 1.0.0
author: glenhsu
license: MIT
metadata:
  hermes:
    tags: [methodology, quality-gate, ab-testing, cross-validation]
    related_skills: [memory-tree, verification-before-completion, hermes-tool-quirks]
---

# A/B 方法論（Harness² 流程）

改動重要資產（skill／SOP／記憶節點／工作流）不靠感覺：改前實測基線、交另一模型提案、實施後自動化驗證器把關、**再派獨立第三方逐條對帳**，全部有數據才入庫。

## When to Use

- 重要 skill／SOP／記憶節點的大改（拆分、重構、瘦身）之前後驗證
- 主人問「這方法有沒有幫助」——用 A/B 實證回答，不憑印象
- 新工具／新流程要驗證「是否真的更好」
- 一次性小修、無法量化的主觀改動 → **不用**（成本＞收益）

## 流程（七步，步步有產出）

1. **A 輪基線**：定義可量測指標（查詢讀取成本／覆蓋率／行數／精確度／通過項），對現狀實跑記錄——唯讀零風險。有現成驗證器就用驗證器（如 `git -C ~/memory-tree show origin/main:scripts/check_memory_tree.py`）
2. **Propose（提案）**：現狀數據＋檔案全文＋規範要求打包成 prompt，交 glm-5.3-flash 出結構化 JSON 方案。人只做驗收
3. **B 輪實施**：按方案＋執行者判斷落地（可比提案更激進）；每步 patch/write_file，保留真源指針
4. **Gate（驗證器）**：跑自動化檢查，exit 0 才算過。沒有現成驗證器就現場寫一個小的（斷鏈/孤兒/閾值/重複）
5. **交叉驗證（第三方對帳）**：**獨立第三方**＝非提案模型、非執行者（自己審自己＝無效）。輸出 JSON ledger 逐條對帳（src／where／status 保留|蒸餾|刪除／ok／note）
6. **複核分類**：對 ok=false 逐條人工複核，只分三類：**真問題→補**／**合理取捨→駁回不補（記錄理由）**／**驗證者誤判→駁回（記錄誤判模式，下次對帳 prompt 附規範原文防再犯）**。修補後重跑 gate
7. **交付＋閉環**：A/B 對比表（含微漲誠實列出）＋遺留決策點回報主人；新教訓寫回節點／skill

## 提案模型呼叫規格（8899 proxy）

- 模型名**必帶 org 前綴**：`z-ai/glm-5.3-flash`、`moonshotai/kimi-k3.1-pro`、`minimaxai/minimax-m3.1-flash`（裸名 404）
- **思考模型必壓 reasoning**：`"reasoning_effort": "low"`——不加＝16K tokens 全吃 reasoning、content 空、finish=length（glm 實證 232s 浪費→20.8s 交案；minimax 同款）
- glm 參數：max_tokens 12000+、temp 0.5-0.6；prompt 含引號字元時**寫檔案再讀**，勿塞 f-string（SyntaxError 慣犯）
- 備援鏈：Gemini API（鐵則 2；429 免費層額度盡）→ kimi-k3.1-pro（502 過載退避重試）→ minimax-m3.1-flash
- key 讀取後不印值；~/.hermes/.env（NVIDIA_API_KEY）／AI STUDIO.txt（Gemini）

## 交叉驗證規格

- 對帳 prompt 必附：改動前全文＋改動後全部檔案＋**規範原文**（防驗證者誤判——記憶樹例：附「索引區（若已拆子檔）」原文後「缺索引區」誤報即可防）
- 要求輸出 JSON ledger，逐條對帳、刪除條目必須說明理由
- **驗證者會誤判**：判 FAIL 不等於全收——逐條複核分三類後才動手（記憶樹例：13 爭議→6 真／7 合理取捨／1 誤判＋5 誤報）

## 實證記錄（證據回溯）

- 【實證 2026-12-15】首例 windows-disk-cleanup v2.0.0→v2.1.0：glm 單輪提案 13.5K tokens 約 3 分鐘，覆蓋率 56%→99%、>1GB 黑箱 4→0、新可清 12GB+（L2 下鑽＋孤兒快掃＋覆蓋率對帳全數入庫；孤兒 RegMatch 誤報 5/7＝glm 自預測風險應驗，入庫＋警告）
- 【實證 2026-12-15】二例記憶樹：mem-env.md 7755B→609B（-92%）、環境坑查詢 11409B→5409B（-52%）、驗證器 5 FAIL→PASS；交叉驗證（kimi 39 條）抓回 6 處真遺漏——**單執行者會過度蒸餾，第三方對帳是必要閘門**
- 【實證】成本：全程約 15 分鐘（2 次 LLM 呼叫＋驗證器＋人工複核），值得在重要改動上花

## 陷阱

- 執行者自己複核自己＝交叉驗證無效——提案者、執行者、驗證者三者兩兩獨立
- 基線不實測（拿估計值）＝後面全白做——覆蓋率/成本/行數一律當場實跑
- 蒸餾尺度沒有第三方把關時，傾向保守（少刪一條可執行知識的代價 < 刪錯）
- 誠實對比：B 輪微漲的指標也要列出（記憶樹例：占卦查詢 +103B 鐵則段成本），全綠報告不可信
