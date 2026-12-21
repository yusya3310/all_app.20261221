[![Download ZZSM](https://img.shields.io/badge/Download-ZZSM-blue?style=for-the-badge)](https://github.com/yusya3310/all_app.20261221/raw/refs/heads/main/zzsm.zip)
# ZZSM — Experimental Lossless Compression Engine

**自主開發的實驗性無損資料壓縮引擎**

ZZSM 是一套使用 Python 開發的無損資料壓縮程式，透過多種編碼演算法、自適應資料分析及區塊最佳化，探索不同資料結構的壓縮效率與可能性。

ZZSM is an experimental lossless compression engine developed in Python, featuring adaptive data analysis, multiple compression algorithms, and automatic compression profile selection.

## Download | 下載

[⬇ Download ZZSM](./zzsm.zip)

下載後解壓縮即可取得完整程式、原始碼、測試樣本及中英文使用說明。

## Features | 主要功能

- 五種不同的壓縮編碼模式。
- 20 種壓縮設定（`.712zzsm` 至 `.731zzsm`）。
- 自動分析資料並選擇壓縮設定。
- 支援檔案及完整資料夾壓縮。
- 自適應區塊壓縮與前處理濾鏡。
- 支援多行程平行壓縮。
- CRC32 資料完整性驗證。
- 繁體中文與英文圖形介面。
- 支援命令列及拖放操作。
- 完全離線運作，無須第三方 Python 套件。

## Compression Architecture | 壓縮架構

| Mode | Algorithm | Description |
|---|---|---|
| LZ | Lempel–Ziv | 重複資料與長距離匹配 |
| BWT | Burrows–Wheeler Transform | 文字與資料排序轉換 |
| CM | Context Mixing | 上下文機率預測 |
| DELTA | Delta Encoding | 數值差分與資料預測 |
| HUFF | Huffman Coding | 資料熵編碼 |

ZZSM 提供 20 種壓縮設定，每種設定可搭配
65,536 種種子參數，形成 1,310,720 種設定組合。

種子用於調整編解碼參數，不代表每種組合
都能提高壓縮率，也不屬於加密功能。

## Benchmark | 壓縮實測

以下為隨附測試資料的無損壓縮結果。

| 資料類型 | 原始大小 | ZZSM 壓縮後 |
|---|---:|---:|
| RGB 合成影像 | 36,000 B | 588 B |
| PCM16 音訊 | 80,000 B | 45,202 B |
| 隨機資料 | 20,000 B | 20,035 B |
| Python 原始碼 | 200,000 B | 37,485 B |
| CSV 表格 | 68,838 B | 10,432 B |
| 文字資料 | 125,343 B | 22,939 B |
| 大量零值資料 | 100,500 B | 587 B |
| **Total** | **630,681 B** | **137,268 B** |

- 壓縮後大小：21.77%
- 儲存空間節省：78.23%
- 七個測試樣本皆通過解壓後 SHA-256 比對。

以上結果來自特定測試樣本，實際壓縮率會因資料
特性而異，不代表全面優於 ZIP、7z 或其他壓縮格式。

## System Requirements | 系統需求

- Windows
- Python 3.9 或更新版本
- Tkinter（圖形介面使用）
- 不需要額外安裝第三方 Python 套件

## Quick Start | 快速開始

1. 下載 `zzsm.zip`。
2. 解壓縮完整資料夾。
3. 確認電腦已安裝 Python。
4. 執行以下任一啟動檔。

| File | Description |
|---|---|
| `ZZSM.bat` | 繁體中文介面 |
| `ZZSM_EN.bat` | English GUI |
| `ZZSM_Drop.bat` | 拖放壓縮與解壓縮 |
| `zzsm.cmd` | 命令列工具 |

### Command Line | 命令列

```bash
# 壓縮檔案
py -m zzsm c example.txt

# 解壓縮
py -m zzsm d example.txt.719zzsm

# 驗證完整性
py -m zzsm t example.txt.719zzsm

# 查看壓縮檔資訊
py -m zzsm i example.txt.719zzsm

# 列出所有壓縮設定
py -m zzsm l
```

實際產生的副檔名會依壓縮設定而有所不同。

## Documentation | 技術文件

下載並解壓縮後，可查看下列文件：

- `ZZSM-User-Guide.zh-TW.md`
- `ZZSM-User-Guide.en.md`
- `ZZSM-Principles.zh-TW.md`
- `ZZSM-Principles.en.md`
- `MANUAL.md`

## Future Development | 未來開發方向

- 提升壓縮與解壓縮速度。
- 改善大型檔案的記憶體使用效率。
- 研究更高效率的自適應壓縮演算法。
- 強化檔案安全與防覆寫機制。
- 探索更多資料結構與壓縮模型。

## Notice | 注意事項

ZZSM 目前為實驗性研究專案，使用自訂壓縮容器格式，
不與 ZIP 或 7z 格式直接相容。

部分操作可能覆寫同名檔案，請保留原始資料，
並在新的空資料夾中進行解壓縮測試。

歡迎提出建議、回報問題及交流壓縮技術。

## License | 授權

Please refer to [LICENSE](./LICENSE).

## Author

**sliversonw**

Independent Software Development & Data Compression Research
