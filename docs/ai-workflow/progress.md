# AI Development Progress

CleanArchitecture.Northwind 的輕量跨會話交接紀錄。僅保存目前狀態、最近的重要進度與下一步，不重複 `tasks.md` 的完整驗收條件或 `reviews/` 的 Findings。

規範來源：`AGENTS.md`（工程與 Codex Review Contract）、`CLAUDE.md`（Claude Code 協作流程）；任務狀態以 `tasks.md` 為準。Git 工作樹及實際檔案是實作狀態的依據。

## Current State

- **Current Task:** NONE
- **Task Status:** NONE
- **Risk Level:** NONE
- **Current Phase:** IDLE
- **Current Branch:** NOT_CHECKED
- **Working Tree:** NOT_CHECKED
- **Last Codex Review:** NONE
- **Last Commit:** NOT_CHECKED
- **Last Updated:** NOT_RECORDED

## Latest Progress

- 尚未開始任何已登記的開發任務。

## Pending Work

- NONE

## Known Issues / Blockers

- NONE

## Session Handoff

### Context

- 尚無需要恢復的未完成任務。

### Next Actions

1. 閱讀 `AGENTS.md`、`CLAUDE.md` 和 `docs/ai-workflow/tasks.md`。
2. 檢查 `git status`、目前分支、實際 diff 與相關程式碼。
3. 比對任務紀錄與工作樹；有落差時先釐清，不得假定進度文件正確。
4. 僅恢復已獲授權的工作；沒有明確任務時不自行開始下一個待辦。

## Update Rules

- 於重要階段轉換、出現阻礙、發生影響下一會話的決策，或交接前更新；不要求每次工具呼叫都寫入。
- 更新時記錄實際日期、目前 Task ID、階段、最後完成的具體工作、待辦與阻礙。
- `tasks.md` 是任務及驗收條件來源；本檔案不能自行將任務宣告為 `COMPLETED`。
- Review 結果以 Codex 實際輸出和 `reviews/TASK-ID-review.md` 為準；不要將推測寫成已審查。
- 測試／Build 結果僅記錄本次確認過的證據；跨會話後若程式或環境變動，須重新驗證。
- `Last Commit`、`Current Branch` 和 `Working Tree` 應依實際 Git 查詢更新，不能由紀錄猜測。
- 切換任務或完成任務後，移除已無用途的交接內容；重要歷史保留於 `tasks.md`、Review 紀錄及 Git。
- 不記錄密碼、Token、憑證、未遮罩個資或完整機密環境值。
- 本檔案不得設定 `Review gate: Disabled` 或另行定義與 `AGENTS.md`／`CLAUDE.md` 矛盾的工作政策。
