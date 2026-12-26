# Repository Memory

## Stable Context
- **記憶工作流**：本倉庫採用 *issue‑driven* 的記憶流程。每日由活躍的 Issue Agents 從過去 30 天、最多 100 個 Issue 中抽取資訊，產出 `.memory/daily/*.json` 快照。  
- **手動筆記**：`shared/manual.md` 為長期記憶的唯一手動維護來源，裡面列出的 **穩定規則、長期決策、常見限制與 repo 習慣** 必須被所有 agents 共同遵守，且 **不會被自動流程覆寫**。  
- **摘要方式**：每日快照使用 *deterministic* 摘要演算法，保證同樣的 Issue 集合會產出相同的主題與決策描述。  
- **無 Issue 時的行為**：若當日無可用 Issue，agents 只會 **保留既有記憶**，不會產生新內容或刪除舊資料。  

## Recent Themes
- **2026‑12‑19 至 2026‑12‑26**：連續八天的每日快照皆顯示「本次整理視窗沒有可用 issue」，因此 **未偵測到任何跨 Issue 主題、決策或標籤**。  
- **無新決策**：每日報告均寫明「目前沒有新的跨 issue 決策」。  
- **無熱門標籤**：`Top Labels` 欄位皆為 `none`，說明近期 Issue 活動極少或不存在。  

## Constraints
1. **不複製原始 Issue 文字**：自動產出的記憶必須是經過蒸餾、概括的
