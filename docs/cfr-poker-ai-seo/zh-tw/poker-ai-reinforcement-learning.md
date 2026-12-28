# 撲克 AI 強化學習：反事實價值與策略訓練

撲克專案中的神經網路可能用於估計續局價值、近似策略，或學習求解器產生的標籤。這些目標不能互換。若不知道訓練目標、正規化、資料切分和後續評估，單看 loss 下降無法判斷策略品質。

## 對照學習模組

倉庫把反事實價值計算放在 [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv)，智能體與學習元件放在 [rela/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/rela)，監督策略則放在 [supervised_strategy/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/supervised_strategy)。請查看相關 [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf) 和入口程式，確認實際目標與張量定義。

價值模型要核對玩家視角、收益尺度、手牌索引和公共狀態輸入。策略模型則要檢查動作順序、合法動作遮罩和機率正規化。陣列形狀一樣，不代表資料語義相同。

## 讓驗證結果可解讀

記錄自我對弈資料如何產生，並確認近似重複狀態是否可能同時出現在訓練與驗證集。網路擬合指標與遊戲層評估應分開報告。比較檢查點時，使用相同對手集合和基準協定。

MasterAI 的 [REPRODUCIBILITY.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md) 要求記錄模型雜湊、設定、訓練參數和機器可讀日誌，才能把策略結果對回產生它的模型檔案。

延伸閱讀：[自我對弈資料](poker-ai-self-play.md) · [遞迴求解](recursive-poker-solving.md) · [基準指標](poker-ai-benchmarking.md)
