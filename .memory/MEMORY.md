# Repository Memory

## Stable Context
- **資料來源**：所有長期記憶皆以 GitHub Issue / Comment 為原始依據，手動維護的 `shared/manual.md` 只作為 **摘要與規則**，不會被自動覆寫。  
- **記憶流程**：  
  1. **Issue agents** 每日掃描最近 30 天內的 Issue，產出 `daily/*.json` 快照。  
  2. **Compact‑memory workflow** 讀取這些快照與 `shared/manual.md`，蒸餾出可重用的長期記憶。  
  3. **龍蝦群** 只保留 **規則、決策、限制、未完成事項**，不直接複製原始 Issue 文字。  
- **Repo 習慣**：  
  - 所有跨 Issue 的決策與主題必須在每日快照中標示，若無則視為「暫無可辨識主題」。  
  - `shared/manual.md` 應僅包含 **穩定規則、長期決策、常見限制**，不應成為日誌的備份。  
- **穩定規則**（截至目前可確認）  
  - 只在 `shared/manual.md` 中記錄 **抽象概念**，不放原始 Issue 內容。  
  - 每日快照若無可用 Issue，則保留既有記憶，不新增或刪除。  
  - 所有未完成事項（Open Loops）必須在 **Open Loops** 區段列出，待後續 Issue 更新後再處理。  

## Recent Themes
> 近期（過去 30 天）未偵測到任何跨 Issue 的共通主題或重複出現的議題。  
- **觀察**：每日快照皆顯示「本次整理視窗沒有可用 issue」，表示目前 repo 內的 Issue 活動極低或已全部關閉。  
- **不確定性**：若有隱藏或未被 agents 捕捉的 Issue，可能未被納入本記憶。  

## Constraints
1. **不複製原始 Issue 文字**：所有記憶必須以概念或規則形式呈現。  
2. **手動筆記不可被自動覆寫**：`shared/manual.md` 只作為參考，任何自動化流程不得改寫此檔。  
3. **資訊完整性**：若資訊不足或相互矛盾，必須在此文件中明確標示「不確定」或「缺乏資料
