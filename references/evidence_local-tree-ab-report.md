# 本機記憶樹 A/B 優化成果報告（2026-12-15，ab-methodology 首例套用）

## 方法
ab-methodology 七步：minimax-m3.1-flash 提案（reasoning_effort=low，216s）→ Hermes 執行（逐字搬遷＋機器覆蓋率驗證）→ check_memory_tree.py gate → kimi-k3.1-pro 獨立對帳（503 退避後 200）→ 複核。

## A 輪基線
- Gate：PASS（1 警告：mem-tts-pronunciation 5507B 超閾）
- 樹：49,975B / 19 檔；查詢成本 Q1 破音字 9056B／Q2 風格禁令 5632B／Q3 n8n 5366B／Q4 GitHub 5253B

## B 輪實施（4 家族拆分，19→28 檔）
- mem-tts-pronunciation → 路由＋reading＋dictionary
- mem-channel-persona → 路由＋core＋script
- mem-ai-collab → 路由＋dispatch＋discussion
- mem-terminal-ops → 路由＋background＋n8n＋runtime（執行者修正：背景鐵則細節獨立成檔，路由節點不必付 1.2KB）
- 覆蓋率機器驗證：舊檔每一行（非標題/鐵則）在新檔集恰好一次（Counter 斷言），缺失即擋——實跑中抓到 2 次險些遺漏（GitHub 主責節、n8n 鍵名）

## A/B 對比
| 查詢 | A 輪 | B 輪 | 變化 |
|---|---|---|---|
| Q1 破音字檢查 | 9056B | 4073B | **-55%**（含影片紅線變體 7017B，-23%） |
| Q2 風格禁令 | 5632B | 4532B | -20% |
| Q3 n8n webhook | 5366B | 4075B | -24% |
| Q4 GitHub 規則 | 5253B | 3083B | **-41%** |
| Q5 影片教訓 | 1429B | 1429B | 0% |
| 樹總量 | 49,975B | 53,669B | +7.4%（9 新檔鐵則/索引開銷，誠實列出） |
| Gate | 1 警告 | PASS 全綠 | — |

## 交叉驗證（kimi-k3.1-pro，64 條）
- **64 條全 ok=true、lost=[]、verdict PASS——零爭議**
- 對比 WSL 樹同日實驗（39 條 13 爭議、6 處真遺漏）：差異根源＝執行手段——本輪逐字搬遷＋機器覆蓋率驗證，無蒸餾空間；WSL 輪執行時蒸餾（「可比提案更激進」）造成可執行知識流失
- 機械輔助：14 未變動檔 sha256 全同（零損失由雜湊保證，LLM 只審變動面——prompt 63.8K→27K chars）
- kimi 唯一提醒：交付前補跑 gate——已補跑 PASS 全綠

## 遺留（待主人裁決）
1. GitHub repo examples/＝拆分前快照——與本機樹已分歧，同步與否待指示
2. A/B 例行化（每次結構變更都跑）——首例已驗證流程有效，例行化待指示
3. kimi 503 頻率偏高（3 試 2 敗）：重試迴圈可解，離峰更穩

## 成本
全程約 35 分鐘（minimax 216s＋kimi 重試後 ~5min＋人工複核＋覆蓋率腳本開發）
