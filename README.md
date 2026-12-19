# 港式台牌番數表（2026 官方現行 17 張標準）

本公開參考庫整理香港流行之 **17 張港式台灣麻雀（港式台牌／台灣牌）** 官方現行番數標準、官方換牌玩法、拉賬與踢半公式及常見爭議牌例，完整互動查閱、例牌圖解、免費自動計番與開枱記分請前往主站：

- **完整港式台牌番數表（約 190 款牌型即時搜尋）**：[https://hktwmjtgt.com/](https://hktwmjtgt.com/)
- **港式台牌新手 6 課系統入門教學（擲位入座、17 張結構、換牌、計番 5 步與結算）**：[https://hktwmjtgt.com/guide](https://hktwmjtgt.com/guide)
- **開枱準備：抽風擲位入座、築牆 18 棟與開門互動模擬**：[https://hktwmjtgt.com/guide/table-setup](https://hktwmjtgt.com/guide/table-setup)
- **港式台牌官方換牌玩法與四家互動模擬圖解**：[https://hktwmjtgt.com/guide/official-rules](https://hktwmjtgt.com/guide/official-rules)（[完整換牌規則文字版](./docs/official-swap-rules.md)）
- **高清番表一圖流與 4 頁 A4 可列印官方手冊 PDF**：[https://hktwmjtgt.com/printable-chart](https://hktwmjtgt.com/printable-chart)（[直接下載最新 A4 手冊 PDF](https://hktwmjtgt.com/printable-chart/handbook.pdf)）
- **免費港式台牌計番器**：[https://hktwmjtgt.com/calc](https://hktwmjtgt.com/calc)
- **拉賬與反勝踢半計算機**：[https://hktwmjtgt.com/tools/la-calculator](https://hktwmjtgt.com/tools/la-calculator)
- **港式台牌十大爭議牌例解析**：[https://hktwmjtgt.com/cases](https://hktwmjtgt.com/cases)
- **免費線下開枱記分工具**：[https://hktwmjtgt.com/score](https://hktwmjtgt.com/score)

---

## 核心規則摘要（與廣東牌、台灣 16 張台數制之分別）

| 項目 | 港式台牌（現行標準） | 香港廣東麻雀 | 台灣 16 張麻將（台數制） |
| :--- | :--- | :--- | :--- |
| 胡牌總張數 | **17 張**（16 張手牌加 1 張食胡） | 14 張（13 加 1） | 17 張（16 加 1） |
| 開局換牌機制 | **每局換牌 1–2 次**（16 張補花後換牌，蛇骰圍骰加換 1 次，[詳見官方玩法](./docs/official-swap-rules.md)） | 無換牌 | 一般無換牌 |
| 番數計算方式 | **加法累計**（各牌型番數相加，再加底與莊番） | 翻倍級數（滿胡／爆棚制） | 加法計台（底加台） |
| 連勝結算機制 | **1.5 倍續拉＋反勝踢半** | 逐局清結 | 莊家連莊 `2n+1` |
| 大牌標準 | **40 番或以上**（30–39 番為「差一點」） | 視房規（常見 8–10 番起） | 視牌型台數 |
| 即時賞罰 | 暗槓、天槓、一台花等**即收，不計入番數總和** | 多不另設即時賞罰 | 視地方規則 |

---

## 常見高搜牌型番數速查表（現行官方標準）

點擊牌型名稱可前往 [港式台牌番數表（hktwmjtgt.com）](https://hktwmjtgt.com/) 查看完整 17 張例牌、成胡條件與不再計算細則：

| 牌型 | 官方番數 | 明／暗分檔說明 | 詳細例牌與規則 |
| :--- | :---: | :--- | :--- |
| **字一色** | 180 番 | 固定（已包混幺，不再另計） | [查看字一色](https://hktwmjtgt.com/fan/all-honors) |
| **大四喜** | 160 番 | 固定 | [查看大四喜](https://hktwmjtgt.com/fan/big-four-winds) |
| **十三么（十三幺）** | 130 番 | 固定（須門清，不可搶暗槓） | [查看十三么](https://hktwmjtgt.com/fan/thirteen-orphans) |
| **天胡** | 120 番 | 固定 | [查看天胡](https://hktwmjtgt.com/fan/heaven-win) |
| **地胡** | 100 番 | 固定 | [查看地胡](https://hktwmjtgt.com/fan/earth-win) |
| **清一色** | 100 番 | 固定（不再計無字） | [查看清一色](https://hktwmjtgt.com/fan/full-flush) |
| **雙龍匯** | 80 ／ 160 番 | 明 80 番／暗 160 番 | [查看雙龍匯](https://hktwmjtgt.com/fan/double-dragon-meet) |
| **小四喜** | 80 番 | 固定 | [查看小四喜](https://hktwmjtgt.com/fan/small-four-winds) |
| **全姊妹（全姐妹）** | 65 ／ 80 番 | 不分明暗（三相逢 65 番／三般高 80 番） | [查看全姊妹](https://hktwmjtgt.com/fan/all-sisters) |
| **大三元** | 60 番 | 固定（不再另計單組三元牌） | [查看大三元](https://hktwmjtgt.com/fan/big-three-dragons) |
| **小全姊妹** | 30 ／ 60 番 | 不分明暗 | [查看小全姊妹](https://hktwmjtgt.com/fan/small-all-sisters) |
| **嚦咕嚦咕** | 50 番 | 固定（七對加一刻子，共 17 張） | [查看嚦咕嚦咕](https://hktwmjtgt.com/fan/likgu) |
| **十六不搭** | 50 番 | 固定（十六面聽另加番） | [查看十六不搭](https://hktwmjtgt.com/fan/sixteen) |
| **對對胡** | 40 番 | 固定 | [查看對對胡](https://hktwmjtgt.com/fan/all-pungs) |
| **混一色** | 40 番 | 固定 | [查看混一色](https://hktwmjtgt.com/fan/half-flush) |
| **小三元** | 30 番 | 固定 | [查看小三元](https://hktwmjtgt.com/fan/small-three-dragons) |
| **雙般高** | 20 ／ 40 番 | 明 20 番／暗 40 番 | [查看雙般高](https://hktwmjtgt.com/fan/double-pungao) |
| **清龍** | 10 ／ 20 番 | 明 10 番／暗 20 番 | [查看清龍](https://hktwmjtgt.com/fan/pure-dragon) |
| **四歸一** | 5 ／ 10 番 | 明 5 番／暗 10 番 | [查看四歸一](https://hktwmjtgt.com/fan/four-gui-one) |
| **平胡** | 5 番 | 固定 | [查看平胡](https://hktwmjtgt.com/fan/pinghu) |
| **門清** | 5 番 | 固定 | [查看門清](https://hktwmjtgt.com/fan/menqing) |
| **假獨** | 1 番 | 固定 | [查看假獨](https://hktwmjtgt.com/fan/fake-single) |

> 完整 8 大部、約 190 款牌型與例牌請見：[完整牌型目錄](https://hktwmjtgt.com/directory) ｜ [常見牌型速查指南](https://hktwmjtgt.com/guide/common-fan-table)

---

## 官方玩法、拉賬踢半與專題文件

- [港式台牌新手 6 課系統學習中心（擲位入座・17 張結構・官方換牌・計番 5 步・拉賬結算・爭議牌例）](https://hktwmjtgt.com/guide)
- [開枱準備：抽風擲位入座、築牆 18 棟與行牌順序](https://hktwmjtgt.com/guide/table-setup)
- [港式台牌官方換牌參考玩法（每局換牌、擲骰張數與取牌方向）](./docs/official-swap-rules.md)（互動模擬圖解：[官方玩法專頁](https://hktwmjtgt.com/guide/official-rules)）
- [拉賬 1.5 倍續拉、反勝踢半與連莊公式整理](./docs/la-and-kick-half.md)（線上互動試算：[拉賬計算機](https://hktwmjtgt.com/tools/la-calculator)）
- [港式台牌常見爭議牌例對照](./docs/controversial-cases.md)（互動解析：[爭議牌例館](https://hktwmjtgt.com/cases)）
- [計番與拉賬完整指南](https://hktwmjtgt.com/guide/scoring-and-pull-rules)
- [港式台牌與香港麻雀及台灣 16 張規則分別](https://hktwmjtgt.com/guide/hk-vs-tw-mahjong)

---

## 出處與版權說明

本文件整理自 **[港式台牌番表（hktwmjtgt.com）](https://hktwmjtgt.com/)**，由 SellingsVibe 維護，供牌友免費查閱與列印參考；引用數據或牌型標準時請註明出處連結 `https://hktwmjtgt.com/`。
