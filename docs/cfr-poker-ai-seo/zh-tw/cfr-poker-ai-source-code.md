# CFR 撲克 AI 原始碼：專案導覽與審閱清單

一個倉庫可以同時放有求解器、學習程式、服務整合和研究工具，但這不代表它們已封裝成可直接執行的單一產品。MasterAI 公開樹包含 C++ 與 Python 元件、HUNL 遊戲邏輯、CFR 運算、反事實價值、訓練模組、基準檢查及工程整合目錄，審閱時應分層確認。

## 依照目錄追蹤程式

先從 [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) 查看牌局狀態，再讀 [csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc) 的原生運算。接著檢查 [cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv)、[rela/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/rela)、[robot/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/robot) 與 [supervised_strategy/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/supervised_strategy)。[ipc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/ipc)、[proto/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/proto)、[redis/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/redis) 和 [roomlogic/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/roomlogic) 則需沿實際入口確認依賴與呼叫關係。

## 下載或引用前的三項檢查

1. **建置範圍：**找出入口程式，以及它要求哪些必要或選用服務。
2. **實證：**區分檔案存在與整套流程已在你的作業環境建置成功。
3. **權利：**複製或散布程式前，先看授權與第三方聲明。

公開樹同時有 [LICENSE](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/LICENSE) 和 [License.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/License.md)，授權文字存在歧義。再散布或商用前，應向維護者確認適用條款；負責任使用政策不能取代正式授權判定。

效能數字請參考專案的 [基準報告規範](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md)。過往勝率應先視為專案報告快照，待方法與原始資料完整後再談獨立重現。

延伸閱讀：[架構](cfr-poker-ai-architecture.md) · [建置與重現](poker-ai-reproducibility.md)
