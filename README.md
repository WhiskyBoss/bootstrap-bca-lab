# BCa 自助法推論 · Bootstrap BCa Lab

Bootstrap inference with **BCa (bias-corrected and accelerated) confidence intervals**, permutation tests and coverage simulation, implemented from scratch in a single self-contained `index.html` (zero external dependencies).

## Features
- Four interval methods side by side: normal approximation, percentile, basic, and BCa — with bias-correction `z₀ = Φ⁻¹(#{θ*<θ̂}/B)` and jackknife acceleration constant `a = Σdᵢ³/(6[Σdᵢ²]^{3/2})` computed exactly from leave-one-out statistics.
- Five population distributions （常態／對數常態／指數／污染常態／均勻， all labelled 示意模擬） and four statistics (mean, median, 10% trimmed mean, sd), with known true parameter values where analytic.
- Bootstrap distribution histogram with interval markers and true-value line.
- Two-sample permutation test (5000 relabellings, +1 corrected two-sided p-value) with null-distribution histogram.
- Coverage simulation: repeated sampling comparing empirical coverage and mean width of normal vs percentile vs BCa intervals against the nominal level.
- Accurate normal CDF / inverse CDF (Acklam + Halley refinement); seeded RNG; core logic exposed as `window.__app` for testing.

## Disclaimer
非營利教育用途之教學模型。所有資料均為示意模擬範例，推論結果僅供學習 bootstrap / BCa / 排列檢定原理，不構成任何統計、醫學、金融或決策建議。For non-profit educational use only; all data is simulated demo data.
