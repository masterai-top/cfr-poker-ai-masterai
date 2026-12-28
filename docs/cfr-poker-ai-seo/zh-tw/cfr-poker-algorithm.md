# CFR 撲克演算法：遺憾更新與策略平均

反事實遺憾最小化（CFR）常用於不完全資訊遊戲的策略研究。撲克求解不能假設雙方都知道隱藏底牌，因此演算法以資訊集整理決策，並依相關到達權重比較某個動作與當前策略的價值。

## 遺憾與平均策略

在某個資訊集上，動作的反事實價值會與目前策略的價值比較，差值成為遺憾貢獻。不同 regret-matching 變體會用累積遺憾形成後續策略；平均策略則累積多輪迭代中的策略權重。兩者相關，但輸出意義不同。

專案將低階 CFR、博弈樹和運算內容指向 [csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc)，狀態邏輯則位於 [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game)。閱讀策略輸出前，先追蹤狀態編碼、遍歷方式、合法動作遮罩及收益定義。

## 哪些因素會影響結果

迭代預算、動作抽象、剪枝、函數逼近與搜尋截斷，都會改變實際結果。經典遺憾保證有明確假設，不能自動替整套工程流程背書。請保存設定，並以固定評估協定比較策略。

理論背景可參閱 Zinkevich 等人的論文〈Regret Minimization in Games with Incomplete Information〉（NeurIPS 2007）。專案評估欄位見 [BENCHMARKS.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md)。訓練損失下降本身不等於 exploitability 結果。

延伸閱讀：[HUNL 遊戲模型](hunl-poker-engine.md) · [基準規範](poker-ai-benchmarking.md) · [訓練元件](poker-ai-reinforcement-learning.md)
