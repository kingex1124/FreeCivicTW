# SEO、GEO、Search Console 與分析

適用：新增可索引內容、SEO／GEO 調整、分享圖、Google 驗證、Sitemap 無法擷取或 GA 維護。讀取目前 Seo／Site／Analytics 各層，不為了診斷先換整套工具。

## 同一份頁面目錄

`Data/seo.json` 是主頁的搜尋標題／摘要入口。`SeoRepository` 驗證；`SeoService` 合併已發布文章與題目、內容日期及網址，再供 metadata、JSON-LD、sitemap 與 `/llms.txt` 使用。

- 新主頁要登錄；已發布文章／題目的動態路由，沿原 Service 與靜態參數流程加入。
- 每頁初始 HTML 有實際標題、描述、正文與可追溯的 JSON-LD；不同頁不沿用相同首頁摘要。
- 同一個 WebSite／Organization 身分串連頁面、文章與麵包屑；schema type 依實際內容選擇，不替網站捏造專家審查、獎項、評分或發布日。
- `about` 與 `citation` 要跟當頁內容走，主題移頁時同步搬動；不是保留舊頁的一串關鍵字。
- `lastmod`／`dateModified` 取實際內容日期；不使用每次 build 的時間，也不把全站資訊更新日當作所有法規重新查核日。
- 媒體練習的摘要先寫清楚是虛構教學情境，避免搜尋結果把假設當新聞事實。
- 分享圖、favicon 原檔放 Images，透過建置發布；檢查實際網址、尺寸、alt 與子路徑。
- 404 真正回傳404，使用 noindex 並移除錯誤繼承的首頁 canonical；不可用全站回傳首頁200的方式修深層路由。

## origin、basePath 與連結

目前正式站範例是 `https://kingex1124.github.io/FreeCivicTW/`，實際部署仍由 Pages action 取得 origin 與 base_path；不要把使用者帳號或網域複製進每個元件。

| 設定／方法 | 約定 |
| --- | --- |
| `NEXT_PUBLIC_SITE_ORIGIN` | 只含協定與主機，不含 `/FreeCivicTW`、query、hash 或帳密 |
| `NEXT_PUBLIC_BASE_PATH` | 空字串或 `/FreeCivicTW` 等不含結尾斜線的路徑；是建置設定 |
| `next/link` | 傳不含 basePath 的站內路徑，由 Next 補前綴 |
| `SiteService.asset()` | 靜態圖片等發布資源補一次前綴 |
| `SiteService.absolute()` | 統一組 origin + basePath + route，供 canonical 等完整網址 |

不得用 `assetPrefix` 代替 basePath，也不要用會吞掉子路徑的 URL 組裝方式。篩選、追蹤參數與頁內 hash 不另當獨立索引頁。改部署路徑後必須重建，不能只改 out 裡的一份 sitemap。

`build:preview` 的 canonical 指向本機、分析關閉；不要將該產物直接上傳正式站。端口變動時，build 的 origin、預覽伺服器與測試的 canonical 期望要一致。

## GEO 的實際做法

可被 AI 搜尋理解的基礎，仍是可擷取的完整正文、明確問題與回答、機關與名詞的正確關係、原始來源、整理者／編輯責任與時間範圍。不要以關鍵字堆疊或隱藏無關段落換取「AI 友善」。

`/llms.txt` 是沿同目錄產生的可選純文字入口，不是收錄、排名或 AI 引用的必要條件，不能承諾放上去一定被引用。結構化資料描述實際內容，不替資料完整性或官方背書作不存在的保證。

公民島保留滿版，不為 SEO 重加已取消的頁底機關全文。原始機關知識在政府／司法頁預先輸出，島上保留可到達的連結與無 JS 閱讀入口。

## Search Console：驗證與 Sitemap 診斷

根目錄的 `googlec50a17ce59ee8c3c.html` 由 `prepare-static-assets.mjs` 原樣複製至 public，再進入 out；保留 Google 提供的檔名與內容。只有驗證失敗原因確實需要時才另加設定，不無故同時新增多套驗證。

對目前專案型 Pages：

- 資源前置字元應符合 `https://kingex1124.github.io/FreeCivicTW/`。
- Sitemap 的完整位置是 `https://kingex1124.github.io/FreeCivicTW/sitemap.xml`。
- 如果提交框左側已固定專案前綴，右側只填 `sitemap.xml`。但不能只看到表格顯示 `/sitemap.xml`，就斷言 Google 一定收到網域根目錄版本；應點該筆查看實際完整網址。
- `/FreeCivicTW/robots.txt` 不是網域根目錄 `/robots.txt`，不能靠專案子路徑檔案控制整個 host 的爬蟲行為。需要變更根網域規則時，找實際管理根站的 repository，不在本專案硬造一份就說已生效。

「無法擷取」先做唯讀診斷：

1. 取得報告中的完整提交網址、詳細錯誤與最近讀取資訊；截圖不夠時清楚說明未知。
2. 實際請求精確 URL，查看 HTTP 狀態、重新導向後網址、Content-Type 與 body。200 必須是 XML，不是回傳首頁／404外觀的HTML。
3. 驗證 XML、`loc` 的網域與專案路徑、可讀取的頁面，以及是否有根網域 robots 或伺服器問題。比較正確子路徑與根目錄版本，不憑猜測修程式。
4. 一般瀏覽器可讀，不代表已證實 Googlebot 一定可讀；必要時請使用者在 Search Console「網址檢查 → 即時測試」查看擷取錯誤。
5. 查驗後再修正真正的路徑、產物、封鎖或主機問題，重新提交；不要承諾何時收錄、排名或把權限驗證成功說成已建立索引。

2026-11-24 的實際排查曾確認專案路徑 Sitemap 回200、網域根目錄版本回404；這是當時的證據，不是以後每次失敗的固定原因。若工具本身無法連線，不能把工具錯誤當成網站404。

## GA／GTM 的目前決策

使用者最後已要求移除 GA 同意詢問。**目前不重新顯示同意、拒絕、稍後再說或撤回橫幅**；正式部署依環境設定啟用，dev／preview 預設停用。這是產品決策紀錄，不代表「靜態網站沒有個資」或可免除所有地區法律要求；若之後詢問法規或更改蒐集方式，再依具體範圍查核。

設定由 `Config/SiteConfig.ts` 讀取，透過 Analytics Model／Service／Repository／View 實作：

- `GTM-...` 是 Tag Manager container ID，`G-...` 是 GA4 measurement ID，兩者不能混用。
- 不因同時看到兩種ID，就再載入一份 gtag SDK 或重複 config／page_view。先查現有容器及程式怎麼配合；需要 GTM 帳戶內配置時，清楚區分程式已完成與遠端配置尚未驗證。
- 目前 `AnalyticsService.configured()` 檢查啟用與ID格式。環境變數是公開設定，不放秘密。
- `AnalyticsService.track` 保留事件與欄位白名單；不傳姓名、信箱、地址、選票查詢、答題答案、任意搜尋字串等資料。頁面與 referrer 去掉 query／hash，新增追蹤不能繞過這個邊界。
- 廣告相關儲存／個人化目前停用，不能把「預設啟用統計」擴張成同意所有廣告用途。
- Repository 使用官方 gtag 命令所需的 `IArguments` 入 dataLayer；若 lint 提醒 prefer-rest-params，先查格式相容性，不盲改成不同資料結構。現有局部且有理由的 lint 例外，不擴張成全域關閉規則。

測試預設攔截外部分析網域，避免本機驗證污染正式資料。實際分析是否收得到資料，須另外驗證設定與網路事件，不能只看 script 標籤存在。
