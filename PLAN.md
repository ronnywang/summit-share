# g0v Summit 2026 議程推薦卡

讓任何人可以從 g0v Summit 2026 的議程中挑選三場最想推薦的，自動生成一張適合社群媒體分享的圖片，邀請更多人參與活動。

## 功能

- **瀏覽議程**：從 Google Sheets 即時載入所有議程，依日期（Day 1/2）和場地（R0–RH）篩選，支援中英文關鍵字搜尋
- **選擇三場**：點擊議程卡開啟詳細說明，加入推薦清單（最多三場）
- **生成分享圖**：選滿三場後一鍵生成 1200×630px 推薦圖片，適合 Facebook / X (Twitter)
- **下載與分享**：下載圖片或複製含 hashtag 的貼文文案，邀請朋友接力推薦

## 技術架構

純前端靜態頁面，無需後端：

- 議程資料來源：Google Sheets 公開 CSV 匯出
- 圖片生成：瀏覽器內建 Canvas API
- 部署：GitHub Pages（`gh-pages` branch）

## 資料來源

議程資料取自 g0v Summit 2026 官方議程試算表：
https://docs.google.com/spreadsheets/d/1jD0RtB_J4XxcwbgABtHJWo6XECffTLP6_bgzrcy_rqo/

## 開發說明

直接編輯 `index.html`，無需建置流程。本機預覽：

```bash
npx serve .
```
