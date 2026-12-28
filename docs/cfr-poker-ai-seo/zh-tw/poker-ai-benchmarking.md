# 撲克 AI 基準評估：指標、對手與可重現結果

撲克 AI benchmark 不能只列勝率。遊戲模型、籌碼深度、動作抽象、對手實作、座位順序、手數與統計方式都會影響結果。只要其中一項不同，比較回答的可能就是另一個問題。

## 專案要求記錄的欄位

MasterAI 的 [BENCHMARKS.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md) 要求記錄 commit、環境版本、硬體、設定、隨機種子、遊戲條件、對手版本、手數、不確定性及原始產物位置。文件也建議在可行時提供 mbb/game 或 bb/100 等價值指標、決策延遲、記憶體與近似 exploitability。

底池大小不同時，單純勝率容易造成誤讀。發布時應說明指標定義和彙總方法；適當時交換座位並使用重複牌局。訓練、驗證與最終評估結果應分開呈現。

## 如何描述現有結果

README 曾列出對隨機 Bot、規則型 AI 和 CFR 基線的勝率快照。基準文件指出，該次文件更新並未獨立重現這些數值。在方法與原始資料可供重跑前，建議標示為「專案報告結果」。

完整報告應列出 commit、模型雜湊、對手版本、遊戲設定、樣本數、估計值、不確定性區間和限制，並附上 [重現清單](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md)。

延伸閱讀：[GTO 與 exploitability](cfr-poker-algorithm.md) · [自我對弈記錄](poker-ai-self-play.md) · [建置說明](poker-ai-reproducibility.md)
