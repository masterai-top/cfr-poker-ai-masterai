# 德州撲克 AI 原始碼：研究者閱讀指南

閱讀撲克 AI 原始碼時，最好先分清楚遊戲模型與研究結果。MasterAI 將專案定位為單挑無限注德州撲克（HUNL）研究系統，涉及 CFR、自我對弈、反事實價值與離線評估。求解器實驗、訓練流程和面向玩家的服務，驗收條件並不相同。

## 先看遊戲，再追求解器

README 將遊戲狀態邏輯放在 [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game)，將 C++ 搜尋與運算相關內容放在 [csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc)。建議先確認牌面編碼、合法動作、終局收益和玩家視角，再閱讀網路訓練。若不同模組對同一狀態的定義不一致，訓練指標便難以解讀。

學習相關目錄包括 [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv)、[rela/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/rela) 和 [supervised_strategy/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/supervised_strategy)。評估線索可從 [benchmark/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/benchmark) 與 [tests/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/tests) 查起。

## 引用結果前先補齊條件

至少要確認遊戲變體、籌碼深度、動作抽象、對手版本、樣本量與指標。單看勝率，容易忽略底池大小差異造成的波動。專案的 [基準報告規範](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md) 建議記錄 commit、環境、隨機種子、硬體、不確定性估計與原始檔案。

此倉庫定位於離線研究與合法軟體開發。README 本身不能證明所有模組已組成可直接部署的服務，也不能代表歷史實驗已獨立重現。開始建置或評估前，請記下 commit，並參考 [REPRODUCIBILITY.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md)。

延伸閱讀：[CFR 演算法](cfr-poker-algorithm.md) · [HUNL 遊戲模型](hunl-poker-engine.md) · [基準報告](poker-ai-benchmarking.md)
