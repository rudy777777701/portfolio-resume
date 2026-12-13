# portfolio-resume
## 版本回復紀錄（git revert）
我在這次作業中使用 git revert 回復某個 commit，原因是為了測試粉色背景樣式（`style: test pink background color`）後發現與整體簡歷的專業視覺色調不符，因此使用 `git revert` 還原變更並保留完整 commit 歷史紀錄（而非使用會抹除紀錄的 `git reset`）。

## A/B 版本實驗說明（Skills 區塊）
- **採用版本（Version A：`feature/skills-bars`，進度條版）**：已合併至 `main`。進度條能清楚呈現各項核心能力（樂器演奏、團隊領導、活動企劃與儀典統籌、跨領域專題研究）的熟練程度，視覺層次明確，適合簡歷快速檢視。
- **未採用版本（Version B：`feature/skills-tags`，標籤雲版）**：PR 保留未合併。雖然標籤雲版能凸顯多樣性與關鍵字，但缺少具體程度量化，且與全站以卡片與進度條為主的資訊呈現較不一致，故最終採用版本 A。
