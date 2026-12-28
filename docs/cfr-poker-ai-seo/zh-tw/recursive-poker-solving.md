# 遞迴撲克求解：公共狀態、信念與局部搜尋

公共牌局狀態不會揭露雙方底牌，也不會抹去先前行動留下的範圍資訊。遞迴求解會在局部子博弈中進行搜尋，同時把對私有資訊的信念延續到後續計算。

MasterAI README 將公共狀態建模、局部搜尋和持續重解列為研究方向，並列出反事實價值與策略學習模組。這說明專案範圍，不能單憑這段描述就宣稱已逐項重現某篇論文的全部方法。

## 沿資料流程閱讀

先看 [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) 的狀態和動作表示，再追蹤 [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv)、[robot/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/robot) 與 [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf)。需要確認底牌信念如何表示、子博弈根節點如何建立，以及葉節點價值網路接收哪些資訊。

當搜尋被截斷時，邊界節點由模型估值取代精確的後續收益。這些估值本身有誤差與前提。評估時請一併記錄搜尋深度、模型檢查點和遊戲抽象。

## 研究範圍

本文討論離線策略研究，不代表已與第三方撲克平台整合。理論背景可參考 Brown 等人的論文〈Combining Deep Reinforcement Learning and Search for Imperfect-Information Games〉（NeurIPS 2020）。實驗欄位請參閱 [REPRODUCIBILITY.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md)。

延伸閱讀：[CFR](cfr-poker-algorithm.md) · [反事實價值學習](poker-ai-reinforcement-learning.md)
