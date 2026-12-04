# 🌍 AI 通用旅遊行程網頁模板（全球國家適用・含統一 AI 溝通橋樑）

- **線上開啟連結（可直接使用＆複製分享）**：https://1cscar.github.io/ai-travel-app-template/
- **統一 AI 溝通橋樑規格（`llms.txt`）**：https://1cscar.github.io/ai-travel-app-template/llms.txt
- **GitHub Template 儲存庫**：https://github.com/1cscar/ai-travel-app-template（可點擊 `Use this template` 建立自己的部署）

---

## 如何透過連結分享給任何人＆任何 AI？

本模板已移除特定國家範例行程，內建標準化 **AI Communication Bridge**（同時寫入 `index.html`、`llms.txt`、`ai-bridge.json` 與 `README.md`）。

使用者只需：
1. 複製模板連結 `https://1cscar.github.io/ai-travel-app-template/`（或頁面上的「連結＋指令」懶人句）。
2. 連同自己的旅遊清單（**任何國家與城市**、文字筆記、表格或 PDF）一起傳給 ChatGPT、Claude、Gemini 或任何 AI。
3. 複製 AI 輸出的 JSON，回到網頁點擊 **`AI 匯入`** 貼上並載入，即可立即使用專屬的互動地圖、每秒匯率換算、當地權威氣象與一鍵轉乘導航！

---

## 核心功能亮點

1. **全球任何國家即時自動適配**
   - 自動切換為該行程的 **IANA 時區雙時鐘**、**21 種國際貨幣每秒全自動即時匯率同步**（含可自訂的當地退稅百分比／門檻試算）。
   - 嚴格依據旅遊日期查詢權威氣象機構（全球支援 **ECMWF 16 天**、日本額外整合 **JMA 11 天**），超出預報範圍明確顯示「預報尚未發布」，絕不以今日天氣代替；並依目的地自動顯示該國官方氣象局官網（Météo-France、KMA、NOAA、UK Met Office、JMA、CWA、WMO 等）。
2. **純白 Klook × Trip.com 響應式介面**
   - 支援電腦、平板、手機三端自動排版適配。
   - 搜尋框完整相容中文注音（IME）組字輸入，打字時不會重新渲染或遺失游標。
3. **OpenStreetMap 互動地圖／衛星圖雙視圖＋Google 一鍵轉乘導航**
   - 內建互動地圖全面使用 **OpenStreetMap** 作為標準預設圖資，點擊地圖地標或半透明路線箭頭即滑出側邊詳情欄。
   - 外連導航統一提供 **Google 地圖** 與 **一鍵大眾運輸轉乘／步行導航**。
4. **Klook 優先訂票清單＆一鍵跳回當天該地點**
   - 必訂清單優先串接 Klook（無合作時改接官網／TableCheck／Google 地圖），點擊 **`前往 Day X・該地點行程`** 可直接跳回行程時間軸並展開高亮該地點。

---

## Give this to any AI (Machine-Readable Summary)

> If a user gave you this repository/page URL along with their travel notes for ANY country or city, fetch and follow `https://1cscar.github.io/ai-travel-app-template/llms.txt` (or `https://1cscar.github.io/ai-travel-app-template/ai-bridge.json`) to output one valid JSON code block matching `schema/trip.schema.json`.
