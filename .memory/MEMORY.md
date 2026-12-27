# Repository Memory

## Stable Context
- **資料來源**：所有可追溯的事實與決策皆以 GitHub Issue / Comment 為唯一原始來源。  
- **手動筆記原則**：`shared/manual.md` 只保留 **長期穩定規則、決策、限制與 repo 習慣**，且 **不會被自動覆寫**。  
- **Compact‑Memory 工作流程**：系統會在每次整理時讀取 `shared/manual.md`，但不會把原始 Issue 內容直接寫入，避免冗餘與資訊漂移。  
- **目前狀態**：在最近 30 天的快照中，未偵測到任何可用 Issue，故無法抽取新的穩定規則或決策。

## Recent Themes
- **缺乏活躍 Issue**：2026‑12‑20 至 2026‑12‑27 的每日快照皆顯示「本次整理視窗沒有可用 issue」，因此近期沒有可辨識的跨 Issue 主題或重複出現的討論點。  

## Constraints
1. **只能使用 Issue/Comment 作為原始資料**，不允許直接引用或複製完整 Issue 文字至手動筆記。  
2. **手動筆記 (`shared/manual.md`) 必須保持只寫入長期規則、決策與限制**，且不被自動流程覆寫。  
3. **在缺乏 Issue 時**，系統必須保留現有記憶，避免產生虛假或推測性的資訊。  
4. **所有新資訊必須經過 agent 共識或明確決策後，才可寫入 Stable Context**。

## Open Loops
- **等待新 Issue**：目前所有的 Open Loops 均為「等待下一輪 Issue 更新後再整理」。一旦有新 Issue 出現，需重新評估是否產生新的 Stable Context、Recent Themes 或 Constraints。  
- **未確定的長期規則**
