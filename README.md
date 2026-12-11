# usedcars

原廠認證中古車 vs 8891 二手車市場行情比較報告。GitHub Pages 首頁列出所有報告。

| 報告 | 認證車來源 | 產生程式 |
|---|---|---|
| [BMW 318i / 320i Sedan、2 系列 Gran Coupe](bmw_318i_320i_report.html) | bps.bmw.com.tw | `build_report.py` |
| [Mercedes-Benz A-Class / C-Class Sedan](benz_a_c_report.html) | mercedes-benz-select.com.tw | `build_benz_report.py` |

- 比較方式：同車款、同出廠年份，並以里程最接近的 7 台 8891 市場車中位數作為「同里程行情」
- 新車售價：Yahoo汽車 各年式牌價
- 共用引擎：`usedcar_report.py`（8891 抓取、行情統計、HTML 版面）

## 更新資料

```bash
python build_report.py
python build_benz_report.py
```

不帶參數時會即時抓取認證車網站與 8891 的資料並重新產生報告（8891 每頁間隔 1 秒，賓士約需 1 分鐘）。

### New! 標示

每次重建報告時，會拿新資料和上一版的 `*_data.json` 比對：新上架的車在明細表標示 **New!**、圖上以紅色外框圈起，頁首列出新上架／已下架／調價台數，售價欄以 ↓／↑ 標示調價（滑鼠移上看上次價格）。
比對基準是**目前檔案中的** `*_data.json`，所以同一批資料重跑第二次會變成全部「非新」；要重跑請先 `git checkout -- *_data.json *_report.html` 還原到上一版。
