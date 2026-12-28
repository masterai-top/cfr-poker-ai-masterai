# 撲克 AI 自我對弈：資料生成、回放與模型追蹤

自我對弈讓策略在自己的模擬環境中產生經驗。較難的部分，是樣本從生成、回放到訓練的過程中，語義始終一致。如果收集期間規則或模型版本改變，最後的指標可能不再描述同一個實驗。

## 追蹤實驗產物

MasterAI 公開目錄包含 [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv)、[rela/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/rela)、[robot/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/robot) 和 [benchmark/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/benchmark)。請沿流程確認哪個程序產生樣本、由哪版模型標記、資料存放位置，以及後續訓練如何讀取。

每次執行都應保存 commit、遊戲設定、隨機種子、模型檢查點雜湊、樣本產生參數和回放規則。如果不同工作程序載入時間不同，請按批次記錄模型版本。全新、中斷後續跑與恢復執行也應分開列出。

## 避免驗證集造成錯覺

若把高度相似的狀態隨機拆分，訓練和驗證資料可能同時包含近似樣本。可考慮按生成批次或實驗版本切分，並說明原因。正式 benchmark 前應凍結待評估策略並固定對手版本。

[重現清單](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md)涵蓋模型雜湊、訓練參數、產物及評估欄位。程序正常結束，並不足以證明標籤正確。

延伸閱讀：[價值與策略學習](poker-ai-reinforcement-learning.md) · [基準報告](poker-ai-benchmarking.md)
