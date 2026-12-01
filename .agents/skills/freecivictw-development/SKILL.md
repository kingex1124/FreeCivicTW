---
name: freecivictw-development
description: "Develop and maintain the FreeCivicTW 公民自由課 repository. Use for its civic education content, React/Next.js static pages, agency directories, Three.js civic island, SEO/GEO, analytics, accessibility, tests, or GitHub Pages troubleshooting. Applies to this project rather than general website creation."
---

# FreeCivicTW 專案開發

協助沒有公民基礎的人，以白話、可查證的內容理解臺灣民主、機關分工、選舉與媒體識讀。延續既有網站，而非每次重新設計、另建網站或更換發布平台。

本 skill 將本專案對話累積的決策與實際程式核對，整理為可重用的開發指引。整理基準日為 **2026-11-30**；這不是全站法規的查核日。套件版本、機關數、席次、法規及外部網站功能，仍應以當次程式與查核結果為準。

## 使用方式與優先順序

- 從工作目錄辨識含 `package.json`（`name: freecivictw`）、`Data/`、`src/`、`Spec/` 的專案根目錄。以下程式路徑均相對於該根目錄；參考文件連結則相對於本 skill。
- 先看本次要求、工作樹差異與涉及的現有檔案。不要覆寫使用者尚未提交的修改，也不要為完成局部任務重做全站。
- 本次與較新的使用者指示，優先於這裡保存的舊偏好。`Spec/網站架構.md` 是架構依據；`Spec/20261110_第一支功能開發.md` 是初始需求；README、程式與測試用於確認現況。發現衝突時指出並依最新授權處理，不默默恢復已取消的設計。
- 使用繁體中文與臺灣常用詞，說明具體工作、驗證結果與尚未確定的事。頁面標題短，內文完整；不為政治人物推測動機或替讀者選邊。
- 此 skill 不授予提交、推送、合併、部署、修改遠端設定或寄信的額外權限。依當次任務已有的授權完成必要工作；不因歷史操作就自行發布，也不對已授權的例行修改反覆要求確認。

## 核心約束

1. **維持純靜態架構。** React + Next.js App Router + TypeScript；`output: 'export'`，部署產物為 `out/`。Server Components 可以在建置時執行，不代表上線需要 Node.js。不要引入執行時 SSR、ISR、Server Actions、API server 或資料庫來處理現有需求。
2. **維持四層責任。** `View/app → Service → Repository → Data/外部資料`；所有自建資料型別及 Schema 放 `src/Model/`。同一業務主題在每一層集中維護，不為每個方法拆檔，也不把各層混成一個檔案。
3. **原始資料集中。** 業務 JSON 放 `Data/`；圖片原檔放 `Images/`。不人工修改 `out/`、`.next/` 或生成的 `public/Images/` 來當作修正。
4. **保持可讀與可操作。** 重要正文於初始 HTML 可讀；互動按鈕有實際行為。搜尋不清空條件、空結果不偷偷改回預設資料；長文與來源使用既有收合閱讀元件。
5. **先查證再教學。** 法規、司法、選舉、機關權限與新外連功能，查官方或原始資料；保存適用範圍與真正查核日。不可因更新一小節便把舊內容全部標成今天已查核。
6. **維持網址一致。** 內部路由與靜態資源使用既有 Next Link／SiteService；正式 origin 不含專案路徑，basePath 只加一次，同時支援根目錄與 `/FreeCivicTW`。
7. **驗證實際問題。** 修復功能或內容，不以刪測試、關掉 axe、`--force` 安裝或放寬所有來源來讓 CI 變綠。測試規模依本次風險決定，不為單純改字重跑整站大型瀏覽器測試。

## 按任務載入參考文件

只閱讀本次需要的文件；不必每次全部載入。

| 任務 | 讀取 | 用途 |
| --- | --- | --- |
| 新功能、資料模型、內容歸位、分層調整 | [架構與資料地圖](references/architecture-and-data.md) | 檔案位置、頁面分工、共用 TopicContent、資料與來源整合 |
| 公民、司法、選舉、政治識讀、外部查詢工具 | [內容查核與教學](references/content-and-research.md) | 法源、時間、流程分支、容易誤導的觀念、官方與民間來源 |
| 一般頁面、手機、導覽、彈窗、閱讀性 | [UI 與互動偏好](references/ui-and-interaction.md) | 已確認的設計、焦點、返回目錄、主題模式與動畫 |
| 公民島、Three.js、場景或旅程效能 | [公民島](references/civic-island.md) | 滿版限制、標籤層級、操作、人物港口、生命週期與測試 |
| 搜尋收錄、分享資料、GA、Search Console | [SEO、GEO 與分析](references/seo-geo-and-analytics.md) | canonical、靜態結構化資料、Sitemap 診斷、目前分析決策 |
| CI 失敗、套件、測試、區網互動與部署 | [驗證與故障排查](references/verification-and-deployment.md) | 指令、環境、過往故障的證據與修復方式 |

## 完成一項修改

先沿既有主題追查資料、Schema、Service、View 與測試，再選最小而完整的修改面。新增教學主題通常可以沿用 `TopicContentView`，新增查詢入口通常只需擴充既有資料；不必一律新增頁面或抽象層。

新主題涉及可索引內容時，同步檢查來源引用、內容日期、頁內 ID／導覽、metadata、JSON-LD 與 sitemap 日期；這些是同一項內容修改的組成，而非事後才補的裝飾。若主題搬家，舊入口與新位置應一致，不保留兩份容易分歧的正文。

交付前執行與變更相符的驗證，查看實際錯誤節點或畫面。只報告有執行的檢查，不把本機成功寫成已部署，或把自動 axe 掃描寫成完整人工無障礙認證。收尾檢查 diff、生成檔雜訊與自行啟動的預覽程序；不停止使用者原本的開發伺服器。

若後續任務更改了本文件保存的產品決策，同步窄幅更新對應參考文件。不要累積互相矛盾的「以前也說過」規則，也不要把一次故障的臨時繞法變成永久要求。
