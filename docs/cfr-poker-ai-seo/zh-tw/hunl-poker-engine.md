# HUNL 德州撲克引擎：規則、狀態與動作抽象

單挑無限注德州撲克是兩人不完全資訊遊戲。公共狀態包括公共牌和行動歷史，每位玩家另有自己的底牌。求解器必須一致表示這些資訊。若樹中包含非法動作，或終局收益使用錯誤的玩家視角，搜尋再深入也無法修正規則錯誤。

## 檢查遊戲模型的要點

倉庫把牌局規則與狀態處理放在 [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game)。應確認輪次、行動玩家、已投入籌碼、可選動作和終局條件如何表示。HUNL 的按鈕位與盲注會影響行動順序，翻牌前和翻牌後建議分別核對。

無限注下注會形成龐大的動作空間。研究實作常用有限動作抽象控制搜尋規模，但這會改變所求解的模型。因此比較 benchmark 時，必須記錄加注抽象與有效籌碼深度。

## 可優先檢查的回歸案例

- 同一張牌不會出現在兩個位置。
- 行動順序與目前行動玩家欄位一致。
- 弃牌後牌局結束，不再接受下注。
- 平手依模型規則分配終局價值。
- 全押與短籌碼狀態仍符合籌碼守恆。

以上是審閱案例，不代表現有測試已涵蓋每一項。請對照 [tests/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/tests)、[conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf) 中實際使用的設定，以及你要研究的 commit。

專案公開定位為 HUNL 研究；不能只憑名稱推定支援多人桌或所有下注尺度。

延伸閱讀：[CFR 求解器](cfr-poker-algorithm.md) · [專案架構](cfr-poker-ai-architecture.md)
