# StartPage

自訂起始頁（startpage）—— 單檔 HTML、零依賴、離線可用。

- 線上：https://lsisan1212.github.io/StartPage/
- 資料（書籤／主題）存於瀏覽器 `localStorage`（key: `startpage-data-v1`），唔會上傳。
- PWA：`manifest.json` + `sw.js` + `icon.svg`，可安裝、離線開啟。

## 功能

| 分類 | 內容 |
|---|---|
| 書籤 | 多頁面（page tabs）、小工具（widget）分組、list / icons 檢視、masonry 瀑布流、拖曳重排、跨頁拖移、widget 顏色／收埋 |
| 小工具類型 | 連結清單、Crypto 報價（CoinGecko + Binance，可自訂顯示名，紅漲綠跌）、股票報價（騰訊 qt.gtimg，A股/港股/美股，紅漲綠跌）、天氣（Open-Meteo，免 key）、便簽、待辦、計時器／番茄鐘、最常用書籤（click 統計自動生成） |
| 搜尋 | 搜尋列（Google/Bing/DDG/Brave/YouTube/GitHub + AI engines + YT Transcript）+ Command palette（`Ctrl+Shift+K` 或頂欄 `⌘`） |
| 外觀 | 6 主題、強調色、背景（純色／Bing 每日一圖／圖片 URL）、密度（compact/cozy/spacious）、三語 i18n（en/繁中/简中） |
| 數據 | 匯出／匯入 JSON、複製／貼上、QR 碼傳送、5 位數字 code 傳送、匯入瀏覽器書籤（Netscape `bookmarks.html`） |
| 快速新增 | 拖 URL 落頁面 → 彈窗揀 widget 加入；`+ Widget` 選類型新增 |
| Bookmarklet | 書籤 URL 可填 `javascript:…`（唔會被補 `https://`，顯示 JS 圖示）；由書籤卡／搜尋建議／Command palette／搜尋列都可執行，喺當前分頁跑；匯入 Netscape `bookmarks.html` 亦保留。⚠️ 只加到自己信任嘅 bookmarklet，佢有目前頁面嘅完整 JS 權限 |
| 頁面密碼鎖 | 任何 page tab 可設密碼；解鎖前只見到 🔒 解鎖畫面（widgets 全部唔渲染），改名／刪頁／加入小工具／拖 widget 入去都要先解鎖 |

## 頁面密碼鎖

- **設定**：開 Settings → 勾 `Edit mode`（或該頁已上鎖時）→ tab 右邊出現 🔒 鍵 → 輸入兩次密碼。
- **解除**：再按 🔒 → 輸入現有密碼 → 確認。
- **解鎖**：直接在 tab 上按一下，或喺鎖畫面輸入密碼；**每次重新載入頁面都要再輸入一次**（解鎖狀態只存在記憶體）。
- 密碼以 `SHA-256(salt + 密碼)` 加鹽 6000 輪存於 `page.lock`，唔存明文。
- 上鎖頁面嘅書籤唔會出現喺全域書籤搜尋／Command palette／最常用書籤；匯出、複製、QR、5 位 code 傳送都會先要求解鎖所有上鎖頁面。
- ⚠️ **只係 UI 層防護，唔係加密**：資料仍然以明文存喺 `localStorage`／匯出 JSON，識用 devtools 嘅人可以直接讀到。唔好當佢頂得住真正攻擊。忘記密碼 = 要用 devtools 刪 `page.lock` 或者清 localStorage。

## 加幣入 Crypto 小工具

小工具右上 ✏️ → 填 `CoinGecko IDs`（逗號分隔）。常用 ID：

| 想睇 | 填入 |
|---|---|
| BTC / ETH / SOL | `bitcoin` / `ethereum` / `solana` |
| BNB | `binancecoin` |
| TON | `the-open-network`（舊 id `toncoin` 已失效） |
| ATOM（Cosmos） | `cosmos` |
| WLFI | `world-liberty-financial` |
| BTCDOM（Bitcoin Dominance） | `binance:BTCDOMUSDT` — CoinGecko 冇，走 Binance futures |
| 其他 Binance 現貨／合約 | `binance:BTCUSDT`、`binance:ETHUSDT`（先試 futures，再試 spot） |

- **改顯示名**：用 `id=名稱`，例 `cosmos=宇宙`、`world-liberty-financial=川普幣`（名稱可以有空格／中文，但唔可以有逗號）。
- 完整例子：`bitcoin, ethereum, binancecoin=BNB, the-open-network=TON, cosmos=宇宙, world-liberty-financial=川普幣, binance:BTCDOMUSDT=市佔`
- CoinGecko ID 查法：<https://www.coingecko.com> 開該幣 → URL 最後一段就係 id（例：`/en/coins/cosmos` → `cosmos`）。

## 快捷鍵

- `Ctrl/Cmd+K` — 聚焦搜尋列
- `Ctrl/Cmd+Shift+K` — Command palette
- `Ctrl/Cmd+Shift+N` — 新增頁面
- `Ctrl/Cmd+Shift+W` — 新增小工具

## 版本

- 頁底 footer 顯示版本號（link 去 repo）+ 更新日期；`manifest.json` 有 `version` 欄位。
- 目前：v1.5.0（2026-12-07）

## 檔案

- `index.html` — 全部（HTML + CSS + JS 單檔）
- `manifest.json` / `sw.js` / `icon.svg` — PWA
