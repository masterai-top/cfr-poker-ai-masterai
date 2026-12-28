# 撲克蒙地卡羅評估：勝率份額、抽樣與執行時間

蒙地卡羅抽樣透過反覆產生合法結果，估計機率或期望值。撲克中的「合法」不是小細節：已知底牌與公共牌必須先從牌組排除，未知牌範圍的假設也要說清楚。

常見 equity 估計將勝局計為 1、平手計為 0.5、敗局計為 0，再對樣本取平均。這是在指定範圍假設下估計攤牌底池份額，不等同於下注策略、翻牌後行動模型或均衡結果。

## 檢查不同實作是否一致

MasterAI 在 [csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc) 列有 C++ 運算，同時也有 Python 模組和 benchmark 工具。比較原生與 Python 路徑時，應核對牌 ID、平手處理、收益尺度、隨機種子和抽樣數。大型計時之前，可先用能完整枚舉的小案例核對正確性。

有限樣本必然有不確定性；在抽樣假設成立時，增加樣本能降低隨機雜訊，但無法修正錯誤範圍或不同遊戲模型。請說明估計方式及適用條件。

## 執行時間需要上下文

吞吐量會受編譯器、硬體、執行緒、輸入大小和建置參數影響。報告應一併記錄這些資訊，必要時提供平均與尾端延遲。專案的 [基準規範](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md) 可作為欄位清單。

延伸閱讀：[HUNL 模型](hunl-poker-engine.md) · [基準規範](poker-ai-benchmarking.md)
