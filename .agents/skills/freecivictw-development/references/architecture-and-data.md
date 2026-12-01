# 架構與資料地圖

適用：新增或維護功能、調整內容位置、擴充 JSON／Schema、判斷應改哪一層。程式路徑相對於專案根目錄。

## 四層如何分工

| 層 | 責任 | 不應放入 |
| --- | --- | --- |
| `src/Model/` | 領域型別、Props／ViewModel、事件與查詢型別、Zod Schema | JSON 存取、DOM、Service 呼叫 |
| `src/Repository/` | 讀 JSON、API、瀏覽器儲存、第三方資料介接；邊界驗證與技術錯誤 | 商業排序、搜尋比對、JSX |
| `src/Service/` | 搜尋、排序、票別規則、資料組合、ViewModel、SEO 與情境規劃 | 直接匯入業務 JSON、fetch／storage、JSX |
| `src/View/`、`src/app/` | 路由、呈現、呼叫 Service、純 UI 狀態、焦點與事件綁定 | 直接讀 Repository／業務 JSON、重寫領域規則 |

同主題的相關方法與型別在各層各用一個主檔，例如 `CabinetConfidenceModel`、`CabinetConfidenceRepository`、`CabinetConfidenceService`。不建立一個方法一個檔案的碎片，也不建立收納所有領域的巨型 `CommonService`。Next.js 路由檔與必要的 Client Component 邊界不受「硬塞同檔」影響。

`eslint.config.mjs` 已檢查 import 邊界。新增 Props 資料模型也放相應 Model；不要為省事取消 lint 限制。純函式若不需要存取資料，無須建立空 Repository。

## 頁面與內容的目前分工

| 位置 | 主要資料／程式 | 維護邊界 |
| --- | --- | --- |
| `/` | `HomeView`、`CivicPreviewView`、Learning／Civic Service | 三條學習入口；人民、行政與民意卡片可操作；公民島使用精簡入口 |
| `/learn/`、`/learn/[slug]/` | `Data/articles.json`、`learning-paths.json`、Learning 各層 | 入門文章與路徑；新增已發布 slug 需產生靜態頁 |
| `/government/` | `civic-roles.json`、`government-agencies.json`，Civic／Agency 各層 | 中央／地方角色、職掌、任命、質詢、政風、機關目錄 |
| 同一政府頁的完整立法 | `legislation.json`、Legislation 各層 | 立法院及地方議會的三讀、覆議、公布、施行與憲法審查分支 |
| 同一政府頁的公投與罷免 | `civic-participation.json`、Participation 各層 | 全國／地方公投、一般公職與總統副總統罷免的不同路徑 |
| 同一政府頁的倒閣與重選 | `cabinet-confidence.json`、CabinetConfidence 各層 | 不信任案到可能解散、整屆改選、任期與地方對照 |
| `/justice/` | `justice-system.json`、Justice 各層 | 法院、檢察、警察、審判路徑、刑事程序、羈押交保抗告 |
| `/oversight/` | `civil-oversight.json`、Oversight 各層 | 公督盟、經民連等民間組織的工作、成果、倡議與使用界線 |
| `/resources/` | `public-resources.json`、PublicResource 各層 | 以功能為主的便民網站與官方／民間資料入口 |
| `/media-literacy/` 及題目頁 | `media-literacy-scenarios.json`、MediaLiteracy／Exercise 各層 | 證據、作答、修改與解析；情境明示為虛構 |
| `/more/` | `supplementary-topics.json`、Supplement 各層 | 政治攻防、杯葛、憲法法庭、威權與思想控制 |
| `/more/` 的原住民補充 | `election-rules.json`、Election／Supplement／IndigenousElectionView | 共用同一份選舉資料，不另造第二份對照表 |
| `/my-ballots/` | `regions.json`、`election-rules.json`、Region／Election 各層 | 地區及身分情境查詢；完整原住民教學保留在「看更多」 |
| `/civic-island/` | `civic-island.json`、Island 各層及 CivicIsland 各 View | 整合既有機關資料；不複製機關職掌為另一套內容 |
| `/about/`、站台資訊 | `site.json`、Site 各層、AboutView | 初衷、公開聯絡信箱、BobaMe 支持入口、編輯原則 |
| `/sources/` | `sources.json`、Source 各層、SourceCatalogView | 全站來源及更正紀錄 |
| SEO 與索引 | `seo.json`、Seo 各層、`app/sitemap.ts`、`app/robots.ts`、`app/llms.txt/route.ts` | 正式頁面目錄、metadata、結構化資料與內容更新日期 |

名稱與數量以目前資料為準，不把歷史上的「幾個角色、幾篇文章、幾個測試」寫成無理由的固定限制。

## 新增長文主題

優先沿用 `Model/TopicContentModel.ts` 與 `View/TopicContentView.tsx`。目前結構包含穩定 `id`、長短標題、導覽摘要、前言、三個重點、notice、章節與來源；可選流程捷徑、名詞、例子與話術比較。欄位的精確格式與最少數量，以 Schema 為準。

選擇資料集合時，以讀者需要到哪裡找為準：

- 維護「看更多」的主題，沿用 Supplement 並擴充其合法 topic ID。
- 與政府職權、立法、公投罷免、倒閣直接相關的正文放政府頁，沿相應集合或新增清楚的領域集合，不因共用閱讀元件就全部塞進「看更多」。
- 只有獨立責任的領域才新增 Model／Repository／Service；新增領域不代表一定新增頁面。
- 頁面伺服器入口從 Service 取得資料，將 `TopicContentView` 等可渲染內容傳入既有 View slot；保留預先產生的 HTML。

新增或搬動時，一起檢查：

1. ID 在主題、章節、互動目標間唯一且穩定；每個 `flowOverview.target` 存在。
2. `sourceIds` 都可由 SourceService 解析；Service 的來源聚合包含新章節。
3. `scripts/validate-data.ts` 收到新的集合與來源檢查。
4. 側欄、正文順序、手機返回目錄、既有跨頁連結指向同一位置。
5. SEO 的 `about`、`citation`、頁面更新日來源與描述適當更新。
6. 若新增導覽項目導致數量改變，更新真正受影響的測試，保留功能斷言；不要為免改測試而漏放入口。

## 資料、資源與執行邊界

- `@data/*` 對應根目錄 Data，應用程式只讓 Repository 匯入；測試／建置驗證可依自身職責讀取原資料。
- Repository 在資料進入時用 Zod 解析。欄位格式屬 Schema；搜尋、分類、票別、合併與展示順序屬 Service。
- 根目錄 `Images/` 是原檔；`scripts/prepare-static-assets.mjs` 生成 `public/Images/`。Google 驗證 HTML 亦由此腳本原樣複製至 public，不能只手改發布副本。
- 工具要求的 JSON（package、lock、tsconfig 等）維持標準位置，不適用業務資料集中規則。
- 靜態文章／題目 slug 經 `generateStaticParams()` 產生；缺少的路徑不能靠上線後的 SSR 補建。未知路徑保留真正 404。
- View 的純開關狀態不等於商業邏輯。Browser API 在瀏覽器生命週期內使用；跨 Server／Client 共用模組不在頂層匯入 fs 或秘密資料。

新增資料後以真正 build 確認輸出；不要只看 dev 頁面正常就推論 GitHub Pages 可用。
