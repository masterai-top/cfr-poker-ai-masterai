# 單挑無限注德州 AI：先建模遊戲，再談策略

單挑無限注（HUNL）把玩家數縮減為兩人，但仍是不完全資訊且狀態龐大的遊戲。底牌不可見、投注歷史和位置都會影響策略能推斷什麼。若遊戲狀態或收益模型有誤，策略本身再複雜也無法補救。

## 建議核對的狀態細節

倉庫將牌局規則和狀態放在 [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game)，實驗設定在 [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf)，測試線索在 [tests/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/tests)。請核對公共牌、輪到的玩家、已投入籌碼、合法動作與終局收益。按鈕位和盲注會使翻牌前與後續輪次的行動順序不同。

無限注可以產生許多下注尺度，研究系統可能採用動作抽象。每份基準都應記錄抽象方式和有效籌碼深度。專案名稱帶有 Texas Hold’em，並不足以推定支援多人桌或任意下注尺度。

## 快速檢查清單

確認牌不重複、弃牌後牌局終止、平手依預期分池，且全押轉移符合籌碼守恆。接著用簡單狀態人工核對引擎輸出。測試和設定必須與基準使用相同 commit。

延伸閱讀：[HUNL 引擎導覽](hunl-poker-engine.md) · [CFR 策略](cfr-poker-algorithm.md)
