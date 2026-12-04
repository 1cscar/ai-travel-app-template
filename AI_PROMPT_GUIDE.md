# 🤖 AI 旅遊模板指南＆統一溝通橋樑（全球國家適用）

只要複製「一個連結」，連同你自己的旅遊清單（任何國家、文字、表格或 PDF）傳給任何 AI（ChatGPT、Claude、Gemini 等），AI 就能產出完全相容的 JSON 行程，貼回網頁立即變成專屬互動旅遊 App！

---

## 最快 3 步驟（用連結就能完成）

1. 開啟網頁：**https://1cscar.github.io/ai-travel-app-template/**
2. 點擊導覽列 **`🔗 分享連結`**（或首頁 **`複製「連結＋指令」懶人句`**）。
3. 把這串訊息連同你的旅遊清單（不限日本，歐美、韓國、東南亞、台灣或任何國家皆可）貼給任何 AI；拿到 AI 回傳的 JSON 後，回網頁點右上角 **`AI 匯入`** 貼上並載入即可！

---

## 給 AI 讀取的統一溝通橋樑端點

- **Web App 入口（內含 `<noscript>` 完整規格）**：https://1cscar.github.io/ai-travel-app-template/
- **純文字 AI 協議規格（`llms.txt`）**：https://1cscar.github.io/ai-travel-app-template/llms.txt
- **結構化 Bridge 清單（`ai-bridge.json`）**：https://1cscar.github.io/ai-travel-app-template/ai-bridge.json
- **JSON Schema**：https://1cscar.github.io/ai-travel-app-template/schema/trip.schema.json

---

## 資料欄位核心要求

- **`meta`**：目的地 `destination`、`country`、IANA `timezone`、ISO 4217 `localCurrency`、`homeCurrency`、`taxRefund`（當地退稅百分比與門檻）、`weatherAgencies`（當地權威氣象機構連結）。
- **`days[].stops[]`**：務必填寫精確 `lat`、`lng`、當地語言 `localName`/`localAddress`（司機大字卡用）、`transitFromPrev` 轉乘資訊（產生一鍵 Google/Apple 轉乘導航），以及 Klook 優先的 `bookingProvider` / `bookingUrl`。
- **`bookingsChecklist[]`**：優先提供 Klook 中文訂票／訂位連結（`provider` / `link` / `fallbackLink`），並填寫 `relatedDay` 與 `relatedStopId` 讓使用者從必訂清單一鍵跳回當天該地點行程。
