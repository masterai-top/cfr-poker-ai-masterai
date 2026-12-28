# 撲克 AI 可重現性：建置、訓練與評估檢查清單

可重現的撲克 AI 結果，必須先記下程式版本與環境。MasterAI 同時包含 C++、Python、Shell、Protobuf、Redis 整合和歷史元件，因此執行 README 中的指令前，應先確認入口與參數。

## 記錄環境和實驗產物

倉庫的 [REPRODUCIBILITY.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/REPRODUCIBILITY.md) 要求記錄 commit、作業系統、編譯器、Python、CMake、CUDA、PyTorch、Redis、Protobuf 和相依套件版本，也要保留硬體、設定檔、隨機種子、遊戲規則、訓練資料、檢查點雜湊及機器可讀日誌。

請檢查 [conf/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/conf)、[cmake/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/cmake)、[tests/](https://github.com/masterai-top/cfr-poker-ai-masterai/tree/main/tests)，並核對 main.py、run.py 和訓練腳本實際接受的參數。正式投入大量運算前，先在隔離環境跑小型離線檢查。

## 精確描述建置狀態

倉庫裡有腳本，不代表它能在所有系統和依賴版本上正常運作。請保存錯誤和環境變更，不要為了消除失敗而默默刪除測試或斷言。實驗環境中也不要放入憑證或真實使用者資料。

此外，LICENSE 與 License.md 的授權文字不一致；引用、修改或散布前應先確認適用條款。效能報告請參考 [BENCHMARKS.md](https://github.com/masterai-top/cfr-poker-ai-masterai/blob/main/BENCHMARKS.md)，並標明結果屬於專案報告、重現、估算或尚未完成。

延伸閱讀：[基準欄位](poker-ai-benchmarking.md) · [架構導覽](cfr-poker-ai-architecture.md)
