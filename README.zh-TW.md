# Rubric Builder (評估標準與迭代指引)

*其他語言閱讀 / Read this in other languages: [English](README.md)*

## 🎯 專案概述
**Rubric Builder** 是一個結構化的專案，旨在幫助使用者有系統地建立與優化給 AI Agent 使用的評分標準 (Evaluation Rubrics)。透過 Goal Feature 模式，本專案協助建立可靠的 Critic-Actor 回饋迴圈，讓 Agent 能夠基於明確的評分標準進行自評 (Critic) 以及多輪迭代修正 (Actor)，最終產出符合預期的高品質結果。

## 🚀 核心工作流
建立一個有效的 Rubric 需要循序漸進。本專案提供了一系列對應的 Skills 來引導您完成整個生命週期：

1. **建立基準 (Establish a Baseline)**：
   在沒有任何提示或調教的情況下，直接讓 AI 執行目標任務，以獲得最原始的未優化基準產出 (baseline)。
2. **人工審閱 (Human Review)**：
   人工檢視基準結果，將主觀的偏好、審美標準以及具體的問題點蒸餾成客觀觀察。
3. **定義維度 (Define Dimensions)**：
   將找出的問題點歸納並分類成具體的評測維度，並為各維度制定評分級距（如 1-5 分的標準）。
4. **具體規則與反例 (Specific Rules & Anti-patterns)**：
   為每個維度撰寫明確的邊界限制與規則，特別強調 AI 「絕對不能做的事情 (Anti-patterns)」。
5. **多樣化測試 (Diverse Cases)**：
   設計多樣化的測試情境與邊界案例，以驗證 Rubric 的泛用性，避免過度擬合單一範例。
6. **多輪迭代 (Goal Feature Iteration)**：
   運用 Actor-Critic 架構，讓 Agent 根據 Rubric 的自評分數自動進行多次修正，直至達成理想目標。

## 🛠️ 內建 Skills 列表
本專案在 `.agents/skills/` 目錄下包含了針對每個步驟所設計的專屬 Skills 工作流，為你提供漸進式輔助：
- `rubric-baseline`: 建立初始的基準測試產出。
- `rubric-human-review`: 從基準中萃取並定義具體的修正議題。
- `rubric-dimensions`: 將問題組織成可量化的評分維度與級距。
- `rubric-specific-rules`: 制定精確的規則、正例與扣分反例條件。
- `rubric-diverse-cases`: 建立多樣化情境以驗證評分標準泛用性。
- `rubric-goal-feature-iteration`: 執行自動化的批評 (Critic) 與修正 (Actor) 迴圈。
