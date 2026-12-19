# dsh-session-cost-twd

> 🌐 [English](README.md) | 繁體中文

DSH 輸入框下方的兩顆小標籤：

```
[ 3 輪 · 45.2s ] [ 88.4k tokens ] [ NT$0.28 est. ] [ NT$364 balance ]
```

- **NT$ 估算** — 這段對話目前已花多少錢，依 DSH 回報的 token 用量與官方價目計算。
- **餘額** — 你登入 DSH 的 DeepSeek 錢包餘額，換算成新台幣；不需要另開瀏覽器分頁。

兩顆都可點開面板：花費面板有逐輪明細、價格設定與「重新整理」（token 一到就會重算，重新整理會重讀已儲存的價格）；餘額面板有加值／贈金、上次讀取時間與重新整理按鈕。

## 運作方式

- 花費 = 回報的 token × DeepSeek 官方價目，換算成 TWD。cache hit、cache miss 與 output token 分開計價，每一輪依**自己的時間戳**選擇尖峰或離峰費率（尖峰為 UTC 週一至週五 01:00–04:00 與 06:00–10:00；不追蹤中國國定假日）。
- 餘額由插件的 Host 端透過 DSH 自己的帳號服務讀取，與「設定 → 帳號」背後的服務相同；帳號 token 不會離開 Host，瀏覽器只收到貨幣代碼與金額。
- 餘額會在標籤掛載時、每輪結束後、每 2 分鐘、開啟面板時與視窗重新可見時讀取；面板也有「重新整理」按鈕。

## 需求

- 已登入 DSH 內建 DeepSeek 帳號（需要 `connection` 與 `deepseekAccount` Host 服務）。只用 API key 的設定仍可使用花費標籤，餘額標籤會隱藏。
- 以 DSH **2.0.21-next**（client build `0.2.1-rc.4`）建置與測試。Host 路由使用 `ctx.connection.fetch.register`，未來的 DSH 版本可能變更。

## 價格假設

預設值適用於以 **USD 計價**、使用 `deepseek-flash` 的帳號，USD→TWD 匯率 **32.85**：

| 模型 | cache hit（離峰／尖峰） | cache miss（離峰／尖峰） | output（離峰／尖峰） |
| --- | --- | --- | --- |
| `deepseek-flash` | $0.003 / $0.006 | $0.15 / $0.30 | $0.60 / $1.20 |
| `deepseek-v4-pro` | $0.022 / $0.044 | $0.66 / $1.32 | $1.98 / $3.96 |

兩個標籤共用匯率：在花費面板修改後，餘額也會跟著換算。所有設定都可在面板編輯（模型、匯率），並存在瀏覽器 `localStorage` 的 `dsh.session-cost-twd.v2`。

若帳號以 **CNY** 計價，數字會差約一個匯率；請把 `client.js` 的 `MODELS` 表改成 CNY 價格（<https://api-docs.deepseek.com/zh-cn/quick_start/pricing>），並把匯率設為 CNY→TWD（約 4.92）。

## 安裝

**從資料夾**（解開 tarball 或 clone 這個 repo）：

1. DSH → **Plugins** → **Add plugin** → **Install a third-party plugin**
2. 貼上這個資料夾的絕對路徑，或 repo 的 Git URL
3. **Install** → **Enable now**
4. **完全重啟 DSH** — Host 路由只在 Host 啟動時掛載，重新整理頁面不夠

## 注意事項

- 估算不是帳單。實際扣款以錢包為準；面板有平台帳務頁面的連結。
- 標籤合計的是**本 session 從第一輪到現在**的花費，逐輪計算，不會跨 session。
- 明細只計入已載入的回合；如果 DSH 尚未載入完整記錄，差額會以目前費率估算，面板會標示。
- 停用或移除插件會移除兩個標籤與路由；除了 `localStorage` 之外不會寫入任何檔案。

## 測試與驗證

本插件沒有自動化測試套件（依賴 DSH Host 與 client runtime）。手動驗證：

1. 安裝、啟用並**完全重啟 DSH**。
2. 確認兩顆標籤出現在輸入框下方，且每輪結束後花費標籤會更新。
3. 開啟花費面板，改模型／匯率，確認估算與餘額換算更新。
4. 在餘額面板按「重新整理」，確認上次讀取時間更新。
5. 以只用 API key 的設定登入，確認餘額標籤隱藏、花費標籤仍可用。
6. 停用插件，確認兩個標籤與路由都消失。

## 授權

MIT — 見 [LICENSE](LICENSE)。
