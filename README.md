# 自動更新商品導購網站（不需 Google Sheets）

本版本使用 **`data/products.json`** 作為資料源：你只要上傳新版 JSON 檔到主機（GitHub Pages / Netlify / Vercel / Cloudflare Pages），網站就會立即顯示最新商品。

## 如何更新（手機可做）
1. 打開 `admin.html`（本機或上線後皆可）。
2. 在表單輸入商品資訊 → 按「加入清單」。
3. 點「下載 JSON」取得新的 `products.json`。
4. 用手機把主機上舊的 `data/products.json` 覆蓋掉（GitHub App/瀏覽器皆可）。
5. 重新整理網站即顯示最新內容。

> 若你用 GitHub，直接在手機 GitHub App 編輯 `data/products.json` 儲存即可；無需重新部署。

## 欄位格式
與先前版本相同：
```
id | title | price | rating | category | brand | tags | image | url | affiliate_url | note | added_at | updated_at | active
```

## 進階（可選）
- 你可改成讀取 GitHub Raw 檔：在 `assets/app.js` 把 `DATA_URL` 換成你的 raw JSON 連結；之後只要改 GitHub 檔，網站會自動讀新資料。
- 也能把 `products.json` 接到任何你能產生的 JSON API（例如自架的 API 或其他服務）。

> 建置日期：2025-09-16
