# Repository Memory

## Stable Context
- **長期規則**  
  - 只允許將 **GitHub Issue / Comment** 作為原始資料來源，任何摘要或記錄必須以此為根基。  
  - **Shared Manual Notes**（`shared/manual.md`）是唯一的手動維護長期記憶檔案，系統不會自行覆寫此檔。  
  - 任何 **compact‑memory workflow** 只能讀取 `shared/manual.md`，不得自行產生或刪除其中的條目。  
  - 產出 **MEMORY.md** 必須是 **精煉、可重用** 的長期記憶，而非原始日誌或索引頁。  

- **Repo 習慣**  
  - 每日快照（`daily/*.json`）由各 Issue Agent 產出，若當天無可用 Issue，快照會保留既有記憶並標示「無可用 issue」。  
  - 跨 Issue 的主題、決策與開放迴路（Open Loops）僅在有實質 Issue 時才會被記錄。  

- **決策流程**  
  - 只有在 **跨 Issue** 出現共通主題或明確決策時，才會在快照的 **Decisions** 區塊列出。  
  - 目前所有快照皆顯示「目前沒有新的跨 issue 決策」，代表尚未形成任何可持續的決策。  

## Recent Themes
> 近期（過去 30 天）未偵測到任何可辨識的跨 Issue 主題或重複出現的議題。所有每日快照皆顯示「本次整理視窗沒有可用 issue」，因此目前沒有可供蒸餾的近期主題。

## Constraints
1. **資料來源限制**  
   - 只能引用 **GitHub Issue / Comment**，不允許直接複製原始 Issue 文字。  
2. **手動筆記保護**  
   - `shared/manual.md` 為唯一手動維護的長期記憶檔，系統不會自動修改。  
3. **產出格式**  
   - `MEMORY.md` 必須以 **Markdown** 格式呈現，包含四個必須的章節：`Stable Context`、`Recent Themes`、`Constraints`、`Open Loops`。  
4. **資訊不確定性**  
   - 若資訊不足或相互矛盾，必須在相應章節中明確標示「不確定」或「缺乏資料」。  

## Open Loops
- **等待 Issue 更新**：所有每日快照皆顯示「等待
