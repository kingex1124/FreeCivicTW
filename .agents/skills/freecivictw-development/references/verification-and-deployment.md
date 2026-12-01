# 驗證、部署與故障排查

適用：決定檢查範圍、修復 CI／Browser validation、依賴或區網開發互動問題。版本與工作流程以目前檔案為準，以下歷史數值不是永久版本要求。

## 先辨識執行環境

本專案使用 npm 與已提交的 package-lock。先看 `package.json`、`.github/workflows/ci.yml`、`deploy-pages.yml`、Playwright 設定及本次 log，不憑對話裡某次的測試總數判定成功。

Windows 本機使用 PowerShell，瀏覽器測試沿既有 Microsoft Edge channel；Linux CI 使用相符版本的 Playwright 官方容器。開發網址可能是區網IP的3000，正式靜態預覽預設是4173，正式站另有 `/FreeCivicTW` 子路徑。確認實際網址再排查。

先讀 `git status --short`，只改本次任務相關項目。建置可能生成 next-env 的型別引用變動；收尾辨識是否只是本次工具切換產生的雜訊，不能為了乾淨 diff 丟棄使用者既有修改。

## 現有指令與測試分工

| 指令／檔案 | 作用 |
| --- | --- |
| `npm ci` | 依 lock 乾淨安裝；重點是相依樹可重現，不用 force 忽略衝突 |
| `npm run validate:data` | Schema、唯一ID、引用、地區、機關、主題與流程目標等資料檢查 |
| `npm run check` | lint、Next typegen／tsc、單元測試、資料驗證 |
| `npm run build:preview` | 建出本機 origin、分析停用的真實靜態 out；保留指定 basePath |
| `npm run build` | 用指定正式／測試環境設定建出 out，包含資源準備與資料驗證 |
| `npm run preview` | `serve-static.mjs` 提供 out、正確 MIME 與真404；預設4173 |
| `npm run test:e2e` | 對真實 out 執行 Playwright，含互動、無JS、axe及SEO |
| `npm run test:dev` | 開發伺服器／區網來源的互動初始化回歸 |
| `npm audit --audit-level=high` | 現有 CI 套件風險檢查；結果需區分真漏洞與網路問題 |

依任務選測試：

- 單純文案／標題或連結改字：資料與diff檢查，並修正受影響的 locator；不為可逆小改新增鏡像測試。
- 法規教學、資料結構、新主題：資料驗證、型別／必要單元測試、靜態build，確認來源、日期、分支與無JS正文；新的重要行為可補相關瀏覽器測試。
- 共用CSS、導覽、對話框：相關互動、返回目錄、手機大字、深淺色與axe；有影響全站的變更才擴大範圍。
- 公民島：Island單元與分段E2E、實際畫面、面板及生命週期；不要只跑純資料驗證。
- 套件、工作流程、建置設定：相容安裝、check、audit、兩種basePath的建置與相關瀏覽器／dev驗證；正式CI仍保留其完整檢查。

通過後不無理由重跑全套。遇新修改、失敗或未釐清風險再擴大；本機受環境限制的部分如實報告，不能寫成所有平台均已通過。

## 本機靜態驗證

一般預覽可直接：

```powershell
npm run build:preview
npm run test:e2e -- tests/e2e/legislation.spec.ts
```

`playwright.config.ts` 可啟動靜態預覽。測子路徑時，在同一個shell設定再建置及測試：

```powershell
$env:NEXT_PUBLIC_BASE_PATH = '/FreeCivicTW'
npm run build:preview
npm run test:e2e -- tests/e2e/section-return.spec.ts
```

若4173已被使用者占用，不停止對方的server。自選可用端口時，直接設定 `PORT`、相同的 build `NEXT_PUBLIC_SITE_ORIGIN`、`NEXT_PUBLIC_BASE_PATH`，以及測試所需 `TEST_CANONICAL_ORIGIN`，再跑build與預覽。`build:preview` 目前明定4173，單改 PORT 不會自動改已產生的 canonical。

改用根路徑需移除／設空 basePath 後重建；測試環境的變數不要悄悄帶進下一次正式build。沒有必要不要並行執行會同時改 `.next/` 或 `out/` 的typegen／build。預覽程序只清理由自己啟動的那個。

畫面確認使用本機可用的瀏覽器／既有測試工具；保留代表性桌機與手機、深淺色、長內容、縮放字體及實際展開狀態。截圖可存忽略追蹤的 `.qa/`，失敗的 `error-context.md` 與 trace 在 `test-results/`。

## 曾發生的問題：由證據選修法

| 現象 | 排查證據與有效方向 | 不要這樣處理 |
| --- | --- | --- |
| 角色tab、下一步、查詢同時無反應 | 先檢查 console、hydration、`/_next`資源與初始化；比較 localhost、區網與靜態預覽。區網來源由 DevelopmentConfig 依實際私有IPv4加入 allowlist，網路變更後可能需重啟。 | 為每個按鈕加重複事件，或使用萬用 allowedDevOrigins 掩蓋來源問題。 |
| 查詢送出後條件消失 | 查表單原生submit是否重載、控制值／state是否被重設、篩選是否沿Service。保留輸入與選擇、結果與空狀態。 | 將條件清空後顯示預設結果，假裝查詢成功。 |
| 點選單新頁往下跑 | 分辨真正的頁面導航與章節hash、檢查Next與CSS smooth-scroll的互動及當前anchor。 | 每次render強制scrollTop或移除所有頁內導覽。 |
| Browser validation 的 color-contrast | 打開 axe 的違規節點、target、實際前景／背景，檢查深淺色、卡片／標籤／hover與放大字體。若截圖在動畫中，先證明是否暫態，再用穩定完成條件。 | 移除wcag tag、忽略整類對比錯誤、只把timeout拉長。 |
| 三維標籤點不到／測試逾時 | 看camera是否完成、標籤命中位置、overlay擋點、WebGL負載；將中央、地方、手機與旅程按實際情境分段。 | 取消選取、焦點、資料完整與無障礙斷言，無限retry。 |
| 字級放大後水平溢出 | 看最寬元素、grid min-width、長中文標題、表格與select；用既有響應式模式修正。 | 全頁overflow:hidden裁掉無法讀取的內容。 |
| npm ci 出現 TypeScript ERESOLVE | 讀取套件peer範圍，協同更新compiler、typescript-eslint及lock。歷史案例是TS7超出linter所支援範圍，目前package與Dependabot有限制。 | `--force`／`--legacy-peer-deps`，或只改package不更新lock。 |
| Playwright apt／瀏覽器依賴安裝失敗 | 查workflow使用的runner與容器；既有CI採固定Ubuntu 24.04與匹配Playwright版本的官方noble image，預載瀏覽器與系統依賴。 | 在Browser validation再跑apt安裝，關閉測試，或直接跟隨ubuntu-latest升級。 |
| gtag 的 arguments 被lint擋 | 查資料格式及既有具理由的局部lint例外；IArguments與rest array不一定可互換。 | 無條件改格式，或全域關掉ESLint。 |
| Sitemap 無法擷取 | 讀完整提交網址、實際HTTP／XML、子路徑與Google即時測試；另讀SEO參考。 | 只根據截圖的短路徑宣告根因，或把工具無法連線當404。 |

若是本機邊界、網路或安裝環境受阻，保留具體錯誤與已完成檢查。不要把一次平台工具故障寫成產品缺陷，也不把舊日成功的測試數當今天已驗證。

## CI 與 Pages 發布的不變條件

`ci.yml` 的根路徑與 `/FreeCivicTW` matrix都要保留；實際workflow目前使用 `fail-fast: false`，避免一條失敗便看不到另一條結果。`@playwright/test` 與兩份workflow容器tag一起更新；固定SHA的GitHub Actions需有意識地維護，不隨手換成浮動標籤。

正式Pages workflow從 `actions/configure-pages` 取得origin與base_path，依序完成安裝、check、audit、build及Browser validation，再上傳**同一份**out artifact供deploy job發布。不要測一份、重新build另一份才部署，也不把預覽canonical帶進正式站。

新增依賴先檢查必要性、活躍維護、相容性與安全公告；熱門不等於安全。既有安全override應按受影響版本範圍維護，不為修一項依賴廣泛改掉所有舊API。相依及開發版更新不是本次一般內容任務的附帶目標。

Windows檔案操作使用明確範圍與原生PowerShell，尤其同步生成目錄時先確認解析後仍在預定workspace內；不刪除根Images／Data或以git clean清理使用者工作。最後確認路徑大小寫、source與lock變更、意外生成檔以及`git diff --check`。

沒有收到發布授權時，完成可審閱的本機修改與驗證即可。已具發布授權時依其範圍走既有流程，回報實際成功的環境、URL或仍失敗的階段，不將「build成功」等同「已上線」。
