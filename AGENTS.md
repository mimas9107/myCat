# AGENTS.md

Instructions for any AI coding assistant working in this repository live in
[CLAUDE.md](CLAUDE.md). Read that file first and follow it: it covers the
commands, the module map, where configuration and private data live, how the
interface translations work, and the conventions to keep.

The human contributor guide, including how to make your own skin, is
[CONTRIBUTING.md](CONTRIBUTING.md).

# AI Agent 協作指南 (voice enhancement)

本文件定義了參與 `myCat` 語音助理增強專案的 AI Agents 協作規範與任務守則。

## 1. 專案文件組
* README.md: 專案說明文件, 為了減少合併衝突, **frontmatter 必須位於檔案中段, 嚴禁移至檔案開頭**; 保持 frontmatter以上為原作者分支的增量更新內容, frontmatter以下為本分支增量更新內容. 豁免 version-sync-check腳本檢查, 需由 AI Agent檢查 frontmatter對齊版本號.

* CHANGELOG.md: 變更說明文件, 為了減少合併衝突, **frontmatter 必須位於檔案中段, 嚴禁移至檔案開頭**; 保持 frontmatter以上為原作者分支的增量更新內容, frontmatter以下為本分支增量更新內容. 豁免 version-sync-check腳本檢查, 需由 AI Agent檢查 frontmatter對齊版本號.

* SPEC.md: 專案規格文件, 保持原規則, 受 version-sync-check腳本檢查.

* MEMOIR.md: 專案記憶點紀錄文件, 保持原規則, 受 version-sync-check腳本檢查.

### 1.1 文件版號遞增規則 (document_version)

`version-sync-check` skill 與 `project_version` 專門對付硬性的專案程式版本; 文件本身 (`document_version`) 採軟性規範, 但 ISO 精神: **文件內容一有改動, 無論專案程式碼與 `project_version` 是否異動, 都必須更新該文件 frontmatter 的 `modified_date`, 並依下列規則遞增 `document_version`**:

**PATCH +1** (計數範圍: 自上次 `document_version` 異動後的累積 diff):
- 新增圖片/多媒體/附錄連結 — 累計 <10
- 修改 `####` 層級章節 — 累計 <3
- 修改清單項目 (`*`|`-`) — 累計 <5
- 錯字修正 — 累計 <10
- 觸發的類別數合計 <4
- frontmatter 自身異動 (`modified_date`/`document_version`) 不計入

**MINOR +1**: 任一 PATCH 門檻到達, 或出現未列出的變更類型 (新增/改寫/刪除段落、`##`/`###` 標題、表格、程式碼區塊).

**MAJOR +1**: 整份重構或語意不相容調整.

純文件變更不需要在 `CHANGELOG.md` 建立新條目; `project_version` 僅由程式碼/功能變更驅動 (以 `CHANGELOG.md` 為單一事實來源).

## 2. 開發原則與守則
* **先讀文件**：每次啟動任務前，Agent 必須先閱讀 `vendors/PLAN-[1-9][a-zA-Z].md` 與 `SPEC.md`，確保架構認知同步。
* **上游檔案唯讀**：`git ls-tree origin/main` 查得到的檔案為上游作者資產，**嚴禁直接編輯**。分支功能一律在自己的命名空間組合或繼承（subclass / vendor 改名）；需要上游沒有的能力時，於自有模組擴充後組合使用。編輯任何檔案時**嚴禁順手清理上游的註解與 docstring**。
* **嚴守邊界**：負責 `core/` 模組的 Agent 絕對禁止引入 `PySide6` 或任何 Qt 元件。
* **增量更新**：每次完成任務後，若有遇到技術卡點與解法，Agent 有責任更新 `MEMOIR.md`。

## 3. 任務分工藍圖
本專案的開發可分為以下幾個主要 Agent 角色 (或任務類型)：

* **Voice Core Agent (語音核心工程師)**
  * 職責：實作 Task 1 到 Task 6。
  * 專注領域：純 Python 開發，熟悉 `pyaudio`, `faster-whisper`, `numpy` 效能最佳化。
  * 守則：撰寫單元測試以驗證音訊緩衝與 VAD 是否正確運作。
  * 各 Task內部細項運作以[]未完成,[x]以完成拆分細項實作任務.

* **Qt Integration Agent (Qt 整合工程師)**
  * 職責：實作 Task 7 到 Task 8。
  * 專注領域：`PySide6`, `QThread`, `Signal/Slot` 機制。
  * 守則：確保所有的 UI 更新都只在 Main Thread 執行，嚴格防範 Thread Crash。
  * 各 Task內部細項運作以[]未完成,[x]以完成拆分細項實作任務.

## 4. 協作流程
1. 由使用者指定當前要執行的 Task (參考 `vendors/TASK-[1-9][a-zA-Z].md must according to PLAN-[1-9][a-zA-Z]`)。
2. Agent 進行程式碼撰寫與修改。
3. Agent 執行基本的語法或流程檢查。
4. Agent 執行實作任務檢查 [],[x], 需要做寫一致, 一有[]未完成代表 Task未完成不得進入下一個 Task.
5. 提示使用者進行測試與驗收。

## 5. Git 整合策略（開發分支：只 merge，不 rebase）

本節適用於 `feature/vadwakewords-1` 與其 `backup/*` 分支；`main` 只與 `origin/main` 同步，不承載分支功能。

* **禁止改寫歷史**：分支上不得執行 `git rebase`（含 `--onto`、`-i`）、`git pull --rebase`、`git cherry-pick`、`git push --force` / `--force-with-lease`、`git reset --hard`、`git filter-branch` / `git filter-repo`。除非使用者明確要求，且事先建立備份分支並說明影響範圍，否則一律改用 merge。
* **標準同步流程**（依序執行，不可跳步）：
  1. `git fetch origin`
  2. `git checkout main` → `git merge --ff-only origin/main`（main 落後時只快轉，不 rebase、不 squash）
  3. `git checkout feature/vadwakewords-1` → `git merge --no-ff main -m "Merge main into feature/vadwakewords-1"`
  4. 若有衝突：只在工作區與索引解決，完畢後 `git add <檔案>` → `git merge --continue`；嚴禁為了解衝突去改寫既有 commit。
  5. 驗證通過後 `git push origin feature/vadwakewords-1`。
* **衝突解法**：
  * 基本原則是「兩邊都留」；上游檔案（`git ls-tree origin/main` 查得到）唯讀，分支功能只能在自有命名空間組合或繼承，且不得順手清除上游註解／docstring。
  * `pyproject.toml` 的 `version` 是例外：取分支功能序列（目前 `0.3.1`）並保留 `voice` extras；其餘上游新增內容照單全收。
  * `README.md` / `CHANGELOG.md` 的 frontmatter 必須留在檔案中段；兩側條目都要保留，不能因自動合併而丟失。
  * `packaging/io.github.yumiaura.myCat.metainfo.xml` 最新 release 仍為上游 `0.1.38`，與分支 `0.3.1` 不一致，`tests/test_metainfo.py` 因此失敗是已知狀態；未經使用者重新授權不得修改該上游檔來「修好」測試。
* **驗證**：合併後至少執行 `git diff --check`、全庫搜尋 `<<<<<<<` / `=======` / `>>>>>>>`、`ruff check .`、完整 pytest（`QT_QPA_PLATFORM=offscreen uv run --no-sync python -m pytest -q --forked --timeout=60 --timeout-method=thread`），並用 `git cat-file -p HEAD` 確認新合併提交有兩個 parent。既有失敗須與合併前同條件比對，不可直接宣稱通過。
* **推送**：若 push 因遠端有新 commit 被拒，停止並詢問使用者；不可 force push，也不可先 rebase 遠端變更。
* **邊緣情境**：若索引已暫存完整合併結果但 `MERGE_HEAD` 不存在，用 `git commit-tree <tree> -p HEAD -p origin/main` 建立雙 parent merge commit，再 `git reset --soft <new-commit>` 指向它；不要用 `git reset --hard` 或其他會抹掉暫存內容的方式收尾。
