# Development Tasks

CleanArchitecture.Northwind 的開發任務總表。本檔案記錄任務範圍、驗收條件、驗證與 Codex Review 的處理狀態。

以 `AGENTS.md` 為工程及 Review 規範、`CLAUDE.md` 為 Claude Code 工作流程規範；`progress.md` 僅記錄目前工作與跨會話交接，不取代本檔案。

## Tracking Rules

- **Level 0**（文件／非功能性）：可不建立任務。
- **Level 1**（局部低風險）：跨會話或有追蹤需求時建立。
- **Level 2**（功能／跨層）：實作前必須建立任務與 Acceptance Criteria；必須執行獨立 Codex Review。
- **Level 3**（安全、Schema、核心架構等高風險）：同 Level 2，另記錄風險、相容性／回復方式及加強驗證。
- 每個任務使用唯一遞增 ID（例如 `TASK-001`）；不可重用或改寫已完成 ID。
- 只有在**已取得實際證據**後才勾選對應核取方塊；不是等任務結束才一次勾選。
- `COMPLETED` 必須符合任務所屬 Level 的必要條件。不可用 `NOT_APPLICABLE` 假裝完成必要測試或 Review。
- Git Commit **不是預設完成條件**；未經使用者授權不得提交或推送。
- Codex 在 Review Mode 僅讀取；由 Claude Code 更新本檔案與 `reviews/`。不得修改 Codex 的原始 Review 結果。
- 保留簡短事實與證據（命令、結果、Review 檔案）；不要記錄密碼、Token、連線字串或敏感資料。

## Task Index

| Task ID | Risk Level | Status | Objective |
| --- | --- | --- | --- |
| — | — | — | 尚無已建立任務 |

## Task Records

目前沒有任務。新增任務時，複製下方 **Task Record Template** 到本節，替換所有佔位文字，並更新 Task Index。不要將模板當作進行中的任務。

## Task Record Template

> 以下僅為格式模板，不是 `TASK-001` 或任何實際任務；不要勾選或計入 Task Index。

```markdown
### TASK-XXX — <簡短任務名稱>

#### Overview
- **Risk Level:** Level 2
- **Status:** NOT_STARTED
- **Objective:** <目標與預期行為>
- **Affected Layers:** <實際受影響層或 N/A>
- **Scope / Out of Scope:** <範圍與排除項目>
- **Dependencies / Risks:** <重要前提或風險；沒有則寫 NONE>

#### Acceptance Criteria
- [ ] <可觀察、可驗證的業務或系統行為 1>
- [ ] <可觀察、可驗證的業務或系統行為 2>

#### Implementation & Verification
- [ ] Required behavior implemented
- [ ] Clean Architecture boundaries checked
- [ ] Relevant build/tests and other required checks passed
- [ ] Final Git diff inspected
- **Build:** NOT_RUN
- **Tests:** NOT_RUN
- **Evidence:** <實際命令、結果摘要；尚未執行寫 NONE>
- **Skipped / Blocked Checks:** NONE
- **Remaining Risks:** NONE

#### Codex Review
- **Required:** YES
- **Reason:** Level 2
- **Status:** NOT_REVIEWED
- **Review Rounds:** 0
- **Unresolved P0:** 0
- **Unresolved P1:** 0
- **Unresolved P2:** 0
- **P2 Justifications:** NONE
- **Deferred P3:** 0
- **Review Record:** NONE

#### Completion
- [ ] Acceptance criteria satisfied
- [ ] Required verification completed
- [ ] Required Codex Review completed (if required)
- [ ] No unresolved P0/P1 findings
- [ ] P2 findings resolved or explicitly justified
- [ ] Required task/review records updated
- **Completion Decision:** PENDING

#### Git
- **Commit Required:** NO
- **Commit Hash:** NOT_COMMITTED
```

## Status Definitions

**Task Status**

- `NOT_STARTED`：已登記、未實作。
- `IN_PROGRESS`：分析、實作或測試進行中。
- `IN_REVIEW`：等待或處理獨立審查。
- `BLOCKED`：必要的前提、驗證或阻斷問題尚未排除。
- `COMPLETED`：依風險等級完成所有必要條件。

**Verification Status**

- `NOT_RUN`：尚未執行。
- `PASSED`：本次實際執行成功。
- `FAILED`：本次執行失敗。
- `BLOCKED`：因先決條件無法執行。
- `NOT_APPLICABLE`：有明確理由認定不適用（不能用於規避必要驗證）。

**Codex Review Status**

- `NOT_REVIEWED`：尚未送審，僅是追蹤狀態，並非 Codex 的審查結論。
- `BLOCKED`：Codex 發現未解決 P0／P1。
- `CHANGES_REQUESTED`：無 P0／P1，但存在可行動 P2。
- `NO_BLOCKING_FINDINGS`：本次審查範圍內無未解決 P0／P1／P2。
- `INCOMPLETE`：無法充分審查必要內容。

Codex 的原始 Review Status 應如實記錄；Claude Code 可另外在 **Completion Decision** 說明 P2 已修正或已有具體理由接受風險。不可將 `CHANGES_REQUESTED` 擅自改寫為 Codex 的 `NO_BLOCKING_FINDINGS`。

## Completion Policy

1. Acceptance Criteria 必須逐項達成並有證據。
2. 必要的 Build、Tests、Verification 必須實際通過；無法執行時記錄原因與風險，不能宣稱全數完成。
3. Level 2／3 必須完成 Codex Review；Level 0／1 依風險與要求決定。
4. P0／P1 未解決則不得完成；P2 必須修正或附可查證的理由與風險接受紀錄。
5. 完成前必須檢查實際 Git diff，並更新必要紀錄。
6. 未獲授權建立 Commit 時，`Commit Hash: NOT_COMMITTED` 為正常狀態，不影響任務完成。
7. Review 最多三輪（除非使用者另行同意）；達上限仍存在阻斷問題時，標示 `BLOCKED` 並回報。
