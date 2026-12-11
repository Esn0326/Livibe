# LIVIBE

LIVIBE 是以 IMDb 評價網站概念呈現演唱會、場館與互動座位視野的前端 MVP。

目前版本把尚未舉行的「期待度」與演出結束後的「觀眾評分」分開計算，所有分數都會顯示本機樣本數，至少 5 則才列入評分排序，不再以產生式示意分數填充排行榜。場館頁可用 `venue/config/zone` 參數分享指定座位區；真實視野投稿尚未接上，因此不顯示虛構照片數或區域分數。評價、片單與管理設定仍只保存在目前瀏覽器，尚未形成公開、跨裝置的社群資料。

產品功能範圍、限制與後續階段請見 [`docs/mvp-roadmap.md`](docs/mvp-roadmap.md)。

## Source tree

```text
.
├─ index.html                         # 首頁
├─ concert.html                       # 演唱會詳情
├─ venues.html                        # 場館與座位圖
├─ login.html                         # 管理者登入
├─ assets/
│  ├─ css/app.css                     # 全站樣式
│  ├─ data/site-data.js               # 全站資料唯一來源
│  ├─ js/
│  │  ├─ core.js                      # 共用資料轉換與角色權限
│  │  ├─ home.js                      # 首頁控制
│  │  ├─ concert.js                   # 演唱會詳情控制
│  │  ├─ venues.js                    # 場館目錄與互動控制
│  │  └─ venue-maps.js                # 小巨蛋、林口與描點資料
│  └─ venue-maps/                     # 通用場館 SVG
├─ tools/                              # 資料重建、場館匯入與驗證
├─ docs/mvp-roadmap.md                 # MVP 功能、限制與後續路線圖
└─ non/                                # 不參與正式網站載入的歷史與產製資料
```

## Local preview

直接開啟 HTML 可瀏覽演唱會詳情與互動座位圖。手動修改座位圖 SVG 後，執行 `node tools/build-offline-venue-maps.mjs` 更新本機預覽資料；使用場館匯入工具時會一併更新。也可透過本機伺服器預覽：

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

然後開啟 `http://127.0.0.1:8765/`。

## Roles and permissions

目前角色分為訪客、一般會員、內容編輯與最高管理員。最高管理員可刪除所有討論留言、調整每一份場館配置的視野分類，並替個別演唱會場次指定場館座位配置。管理者由 `login.html` 登入，登入狀態存放在目前分頁的 `sessionStorage`，關閉分頁後自動失效。

正式環境可在載入 `assets/js/core.js` 前，由登入系統指定角色：

```html
<script>window.LIVIBE_CURRENT_USER_ROLE = 'super_admin';</script>
```

前端權限只負責介面與靜態預覽。接上正式帳號、留言 API 或資料庫時，刪除留言與修改分類仍必須在後端再次驗證角色，不能只依賴瀏覽器端判斷。

## Site data

演出、國家、城市顯示、繁中／英文名稱、場館卡色票、場館與舞台配置都集中於
`assets/data/site-data.js`。前端與維護工具共用同一份資料，不需要同步多個輸入檔。

## Concert data

演唱會正式清單維護於 `tools/rebuild-concert-catalog.mjs`，目前收錄 2022–2027 年台灣已舉辦及已公告場次；過往場次不會因日期結束而移除。海報來源集中於 `tools/concert-posters.json`，重建時會保留場館資料，只更新 `site-data.js` 的演出內容：

```powershell
node tools/rebuild-concert-catalog.mjs
node tools/validate-project.mjs
```

需要重新擷取官方場館及既有來源的海報時，依序執行：

```powershell
node tools/rebuild-concert-catalog.mjs
node tools/backfill-concert-posters.mjs
node tools/rebuild-concert-catalog.mjs
node tools/validate-concert-posters.mjs
node tools/validate-project.mjs
```

無法由官方場館頁自動配對的場次，分別記錄於 `tools/concert-poster-search-overrides.json` 與 `tools/concert-poster-overrides.json`，避免下一次重建遺失人工查證結果。

場館匯入工具 `tools/import-venue-maps.mjs` 會保留演出與地區設定，只更新同一份 `site-data.js` 的場館內容。

每週查核平台清單、各輪結果及查證來源記錄於 `non/research/concert-data-sources.md`。

詳情頁的官方售票入口優先使用 `tools/concert-ticket-links.json`。同一演出的各場次若有獨立售票頁，可用 `sessions` 依日期指定。已有售票活動頁作為海報來源時，重建也會帶入該入口。

首頁的演出行事曆會直接讀取同一份 `site-data.js`，並跟隨藝人、類型與時間篩選條件更新，不需要維護第二份月曆資料。
