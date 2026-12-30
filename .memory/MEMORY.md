# Repository Memory  

## Stable Context  
- **工作流程**：本倉庫採用 **GitHub Issue + Agent** 的模式，每日由多個 *issue agents* 產出 **daily memory snapshots**，彙整當天活躍的 Issue。  
- **記憶層級**：  
  1. **Shared Manual Notes**（手動維護）用於保存 **穩定規則、長期決策、常見限制與 repo 習慣**。  
  2. **Daily Snapshots**（自動產出）僅保留 **當日可觀測的跨 Issue 主題、決策與未完成事項**。  
- **資料來源**：所有原始資訊皆來自 **GitHub Issue / Comment**，`shared/manual.md` 只作為摘要與指引，**不會被自動覆寫**。  
- **記憶蒸餾原則**：  
  - 只將 **重複出現且跨多日的事實** 轉為長期可重用的 *Stable Context*。  
  - 短暫或僅在單一天出現的資訊，放入 **Recent Themes** 或 **Open Loops**，不寫成永久規則。  
- **目前觀測**：從 **2026‑12‑23** 至 **2026‑12‑30** 的所有 daily snapshots 均顯示「本次整理視窗沒有可用 issue」，因此 **沒有新發現的跨 Issue 主題、決策或未完成事項**。  

> **不確定性**：因為近期沒有任何 Issue 被捕捉，無法判斷是否存在隱藏的長期規則或限制。若未來出現 Issue，需重新評估並更新本節內容。

---

## Recent Themes  
| 日期 | 主題 | 備註 |
|------|------|------|
| 2026‑12‑23 ~ 2026‑12‑30 | **無可用 Issue** | 每日快照皆報告「沒有可用 issue」，表示近期工作可能處於靜止或 Issue 尚未被標記為可見。 |

> **說明**：此段落僅列出最近 30 天內觀測到的唯一重複訊息，並非長期規則。

---

## Constraints  
1. **不直接複製 Issue 原文**：`shared/manual.md` 必須保持摘要形式，避免冗長與版權問題。  
2. **蒸餾原則**：只能將 **跨多日、重複出現** 的資訊提升為 *Stable Context*
