# 記憶樹 A/B 優化成果報告（2026-12-15）

## 方法
Harness² 方法論（Propose–Probe–Compose）套用記憶樹：GitHub 新版規則（ce424cb）體檢本地樹 →
glm-5.3-flash 提拆分方案 → 實施 → 樹驗證器 gate → **kimi-k3.1-pro 獨立交叉驗證**（minimax 502/Gemini 429 後的第三方）→ 按驗證結果修補。

## A 輪體檢（新版驗證器實跑）
- FAIL 5 項：5 個節點檔缺「鐵則」段（mem-env/services/coding-game/iching/playbooks）
- F 閾值：mem-env.md 58 行/7755B——超閾 2.5 倍，混裝 shell/模型/硬體/codex/GitHub 六主題
- 最痛查詢：環境坑要吞 11,409B 才找到一行

## B 輪實施
- mem-env.md 7755B → 609B（-92%），拆 5 子檔：shell(1146B)/python(340B)/model(1122B)/local-llm(1992B)/git(925B)
- 歷史蒸餾成一行路線：Harness²（→A/B 驗收方法已內化）、LookAtMyQuant＋SSD 串流（→翻盤唯一路 NVMe Gen4+32GB）、16h 掛點史（→watchdog 一行）、多模態實測史（→帶圖走子代理一行）
- 5 檔補鐵則段；跨檔重複引言行清除；驗證器 gate 寫進 mem-skill-playbooks-selfmaint.md

## A/B 對比（含常駐 MEMORY.md）
| 查詢 | A 輪 | B 輪 | 變化 |
|---|---|---|---|
| 環境坑（session cwd） | 11409B | 5409B | -52% |
| 本地模型坑（codex） | 11409B | 6366B | -44% |
| 易斷占卦／遊戲／派發 | 4275/6616/8356B | +~100B | 鐵則段成本（換每跳安全可見性） |
| 樹總量 | 24059B（9 檔） | 23032B（14 檔） | -4.3% |
| 驗證器 | 5 FAIL | PASS 全綠 | — |

## 交叉驗證（kimi-k3.1-pro，39 條逐條對帳）
- 判定 FAIL：13 條 ok=false → 逐條人工複核後分三類：
- **真遺漏（已補，6 處）**：①session 磚化繞道（execute_code subprocess）②delegation 熱切換缺 delegation.provider 配對 ③「glm 無圖請求正常」邊界 ④gh CLI 本就無配置（防誤判）⑤codex config 已指向 qwen3.5:4b 實測寫檔通 ⑥舊 .tgz URL 404
- **合理蒸餾（不補，7 類）**：16h 掛點史、watchdog 實彈數據、Harness² 接入細節（框架已棄用、repo 留置可查）、LookAtMyQuant 數據（結論定案已一行＋repo 名已補）、token 移除範圍細節（0 殘留結論已留）、多模態佐證（測試圖/秒數/deleg id）、Q4_K_M 39.1（已刪模型中間值）
- **驗證者誤判（駁回）**：「缺索引區/內容區」——規範原文：索引區僅已拆子檔者需要；樹根本體＝鐵則＋索引合規
- 修補後驗證器：**PASS 全綠**（rc 0）

## 遺留（待主人裁決）
1. skill 本體 behind 23（origin force-push：失敗蒸餾/規則層疊/多 agent 邊界/範例樹未裝機）；本地分叉 ahead 14——對齊需 reset --hard origin/main（先盤點本地 14 commit 差異再確認丟棄清單）
2. 驗證器建議：加「被資源層檔引用的 mem-* 子檔豁免 E 命名檢查」（現出 5 個確認歸類 warning）
3. 交叉驗證者誤判案例顯示：對帳 prompt 需附規範原文（「索引區（若已拆子檔）」），減少誤報

## 方法論收穫
Harness² 流程二次實證：glm 提案（quality 高）→ 執行 → 第三方對帳抓到 6 處真遺漏 → 修補 → 全綠。
「改 harness 不靠感覺」在記憶樹上同樣成立：蒸餾激進度需要獨立審查把關——單執行者會過度刪除可執行知識。
