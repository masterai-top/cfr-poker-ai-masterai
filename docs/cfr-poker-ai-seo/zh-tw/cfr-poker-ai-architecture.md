# MasterAI CFR 撲克 AI 架構：求解器、學習與服務模組

此倉庫同時包含研究程式與工程整合。辨認兩者的邊界，有助於釐清單一演算法模組與完整應用流程的差異。

## 研究元件

README 將 [game/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/game) 對應到撲克規則和狀態，[csrc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/csrc) 對應 C++ CFR 與樹計算，[cfv/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cfv) 對應反事實價值，[rela/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/rela) 對應學習智能體元件，而 [supervised_strategy/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/supervised_strategy) 放置監督策略。 [robot/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/robot) 和 [benchmark/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/benchmark) 提供策略與評估脈絡。

## 工程邊界

目錄還有 [ipc/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/ipc)、[proto/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/proto)、[redis/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/redis) 和 [roomlogic/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/roomlogic)。名稱提示通訊、協定、儲存和房間邏輯用途；實際執行關係仍需沿入口與設定追蹤。目錄存在，不代表整套服務已作為單一部署流程測試完成。

修改共用狀態編碼時，C++ 和 Python 兩側都應檢查。服務改動則需獨立確認協定相容性、設定與錯誤處理，不要與求解器品質混為一談。研究環境也不要放入憑證或真實使用者資料。

延伸閱讀：[原始碼導覽](cfr-poker-ai-source-code.md) · [建置與重現](poker-ai-reproducibility.md)
