# PROJECT_BRAIN：臺北市政府地政局「智慧輿情戰情室 V1.0」
## 核心記憶與專案技術整合基準（Single Source of Truth｜v4.24 全實碼分段驗收定案版）

> **文件更新日：** 2027-01-01
> **文件定位：** 本文件與 `TECH_MAP.yaml` 為本專案唯一真實來源（SSOT）；v4.19 以前之歷史里程碑已封存至 `HISTORY.md`。凡開啟新對話或進行各階段開發，AI 必須嚴格遵守本文件內所有原則、資安鐵律、權限矩陣與實碼規格；**手頭沒有最新實碼前，必須主動向使用者索取，絕不憑記憶臆測欄位或函式**。

---

## 一、 最高指導原則與資安／技術鐵律（Guardrails）

### 1. 最高設計原則
* **自動化優先：** 凡能透過排程、規則引擎、AI 預審、自動併案或綠燈 3 工作日自動結案完成的環節，一律最大化自動化，將人力保留在最終判斷與異常處理。
* **零主機、零資料庫、零外包：** 純前端 GitHub Pages（HTML5 / CSS3 / 原生 JS / Bootstrap 5）＋ Google Sheets ＋ Google Apps Script（GAS）＋ GitHub Actions（Python 3）＋ Gemini API。
* **視覺與文案定調：**
  * 低飽和暖奶油／莫蘭迪護眼色系（暖奶油底 `#FFFDF9`、柔白卡 `#FFFFFF`、柔框 `#EAE5DC`、墨黑字 `#2F2E2C`、霧面灰藍 `#4A6B82`；紅／黃／綠高對比燈號膠囊）。
  * **三段響應式字級（手機／平板／桌機）＋動態縮放：** 全面支援 `--wr-fs-delta`（`A / A+ / A++`，透過 `icons.js` 與 `WARROOM_FONT_SCALE` 跨分頁同步），並鎖定頂部表頭字級不爆版、層級置於彈窗之上（彈窗自表頭下方展開）。
  * **白話化原則：** 前端與後端錯誤訊息嚴禁出現工程變數（如 `EXEC_KEY`、`SENIOR_KEYS_JSON`、`VIEW_KEY`、`STAFF_KEY`、`APPROVER_KEY`、`OFFICE_KEYS_JSON`）或「金鑰」字眼，全面統一稱「**通行碼**」；單位統稱「**權責單位**」（涵蓋局本部 6 科、開發總隊、6 大地所）。
  * **前端抗爆鐵律：** 凡截斷含 Emoji 字串一律使用 `safeSlice()`（`Array.from` 碼點切割）與無損 `safeEncodeURIComponent()`（優先 `toWellFormed()`），嚴禁直接 `.slice()` 劈開 UTF-16 代理對。

### 2. 公部門資安與內網相容鐵律
1. **移除公開靜態輿情 JSON：** GitHub Pages 為 Public Repo，絕不存放任何輿情資料或通行碼明文；所有資料一律帶通行碼向 GAS 請求。
2. **Drive 截圖 100% 走 GAS 驗證代理：** Google Drive 截圖權限一律「僅限本人」，透過 GAS `action=getImage` 驗證後回傳 Base64 Data URI。
3. **通行碼管理與防暴力破解：**
   * 所有通行碼與機敏金鑰僅存於 GAS `PropertiesService.getScriptProperties()`。
   * **禁用網址帶碼（Magic Link）：** 徹底禁用 `?key=` 或 `#key=` 參數；同裝置由使用者手動輸入一次並以 `localStorage` 記憶。
   * **後端防暴力延遲：** 驗證失敗固定延遲 `1.5s`，並以 `CacheService` 累計 10 分鐘異常次數（`AUTH_FAIL_COUNT_10M`，達 15 次寫入 `System_Meta` `LAST_AUTH_ALERT`）。
4. **本地化套件（`vendor/` 鐵律）與 PWA 維運：**
   * Bootstrap 5 打包於 `vendor/bootstrap/`，徹底移除外部 CDN。
   * `sw.js` 僅對本地 `/vendor/` 與 `/icons/` 啟用 Cache-First，跨網域與 GAS API 一律不攔截、HTML 與 `config.js` 走網路優先（斷線回傳 `Response.error()`）。
   * **維運守則：** 日後若替換 `/icons/` 圖示或升級 `/vendor/` 套件但未改檔名，**務必同步遞增 `sw.js` 內的 `STATIC_CACHE` 版號**，確保瀏覽器清除舊快取。部署時亦須確保前端檔名已去除開發尾綴（如 `*_2`）。
5. **信任邊界隔離：** 外部社群爬蟲（Meta Muse / Apify）嚴禁直連主庫，僅寫入獨立中繼表 `地政局輿情_Muse_Staging`，由 GAS 單向拉回過濾。

### 3. GAS 併發與管線隔離鐵律
1. **強制寫入鎖：** 所有寫入操作一律包覆 `LockService.getScriptLock()`（`tryLock(5000~10000)`，逾時回 429）。
2. **唯一鍵（`case_id`）：** 禁用列號，統一採 `TPyyyyMMdd-xxxx`。
3. **表態零覆蓋：** 13 單位回報獨立存於 `Reviews_Log`，一律 `appendRow`。
4. **避開 CORS 預檢：** 前端 POST 強制 `Content-Type: text/plain;charset=utf-8`，body 放 `JSON.stringify(payload)`。
5. **管線隔離與關鍵字 SSOT：** 每日輿情 Word（`PROCESSED_DOC_HASHES`）與 LINE `.txt`（`PROCESSED_LINE_TXT_FINGERPRINTS`）完全獨立；核心詞庫由主表 `Keywords_Config` 維護。

---

## 二、 六級通行碼權限矩陣與統一入口分流（v4.24）

所有人共用單一入口 **`index.html`**（表頭：`臺北地政輿情`；登入頁：`臺北地政輿情戰情室`），依通行碼自動分流；任一頁面登出即一次清除 `WARROOM_VIEW_KEY`、`WARROOM_STAFF_KEY`、`WARROOM_OFFICE_KEY` 並導回 `index.html`。

| 角色層級 | 對應屬性鍵 | 登入後視角與分頁 | 權限範圍與治理規則 |
| :--- | :--- | :--- | :--- |
| **1. 首長** | `EXEC_KEY` | `index.html`（預設「總覽」，可切「重點看板」、「趨勢雷達」） | 隱藏幕僚鈕。雲端記憶（`USER_PREF_EXEC`：排序／星號／隱藏）；詳情左下「指示科室／複製指示＋收合」、右下保留「隱藏此案」；支援綠燈篩選「一鍵隱藏」；可控管趨勢雷達泡泡、AI 簡報、單篇隱藏（共用清單）與「分享給副首長／核稿參閱」開關。 |
| **2. 副首長／核稿長官（6 位獨立碼）** | `SENIOR_KEYS_JSON` | `index.html`（可切「重點看板」、「總覽」、受權時可看「趨勢雷達」） | 雲端記憶（`USER_PREF_<職稱>`：排序／督導科室／星號）；詳情左下「指示科室／複製指示＋收合」、右下「關閉」；趨勢雷達為唯讀（與首長畫面同步，不主動耗 AI 額度）。 |
| **3. 一般總覽** | `VIEW_KEY` | `index.html`（僅「總覽」） | 唯讀總覽，套用 **方案 A 遮罩**（隱藏內部草稿、退回紀錄與誤抓原因）。 |
| **4. 權責單位（13 組）** | `OFFICE_KEYS_JSON` | `review.html` ↔ `index.html`（`office_view` 總覽） | 本科回覆台支援：回報草擬／陳核／奉核／擬澄清、補登交辦、**AI 直派回報誤抓**（退回待幕僚初審，不寫入 AI 教材）、**綠燈主辦自行結案**、**本科自主併案**（自動升燈）、本科新聞稿曝光追蹤。切至 `index.html` 時，非本科案件套用方案 A 遮罩；獲臨時授權時可進入哨兵 2（單科上限 3 組）／3 號。 |
| **5. 一般幕僚** | `STAFF_KEY` | `index.html` ↔ `staff.html` ↔ `errand.html` | 完整初審、派科（含人工指定「其他」室別方案 A）、交辦立案、立即收案、併案／拆案、急爬、新聞稿追蹤、三哨兵詞表維護（UTF-16LE CSV 防亂碼）、切換 `AUTO_DISPATCH_MODE`；代錄核定自動標 `[TaipeiON轉錄]`。 |
| **6. 新聞發言人** | `APPROVER_KEY` | `index.html` ↔ `staff.html` ↔ `errand.html` | 向上相容完整幕僚權限＋親核標記 `[系統親核]`；獨享主庫核心 `INCLUDE` 詞修改權與切換「幕僚代開業務科臨時授權」開關。 |

---

## 三、 治理規則、四哨兵分工與資料退場（v4.24）

### 1. 13 單位、複合分派與「其他」例外規則（方案 A 已實作）
* **常態 13 權責單位：** 局本部 6 科（`測繪科`、`登記科`、`交易科`、`地價科`、`地用科`、`開發科`）、`開發總隊`、6 大地政事務所（`松山地政`、`古亭地政`、`建成地政`、`士林地政`、`中山地政`、`大安地政`），另加 `免派案（趨勢參考）`。
* **6 大地政事務所轄區對照：** `松山地政`（松山、信義、南港）、`古亭地政`（中正部分、文山）、`建成地政`（中正部分、大同、萬華）、`士林地政`（士林、北投）、`中山地政`（中山、內湖）、`大安地政`（大安）。
* **「其他」單位例外規則（方案 A，已實作於 `config_v4.24.js` 與 `staff_v4.24_1.html`）：**
  * 僅限幕僚／發言人於 `staff.html` 人工派案、協辦指定或交辦立案時使用；選取「其他」後可選填自訂室別（如 `資訊室`、`政風室`），存檔組裝為 **`其他（資訊室）`**（未填則存 **`其他`**）。
  * **三不原則：** ① AI 預審（`03_GeminiAndCalibration.gs`）不開放派「其他」，維持 13 單位＋免派案防 AI 偷懶；② 不新增 `OFFICE_KEYS_JSON` 通行碼，由幕僚以 TaipeiON 通知並代管結案；③ 不列入副首長督導清單與業務科哨兵臨時授權名單。
* **AI 直派開關：** 支援 `AUTO_DISPATCH_MODE`（預設 `FALSE` 人工把關）；開啟時由 AI 判定直派並標 `[AI直派]`（遇 `isAiFallback` 自動退回人工把關），業務科可透過「回報誤抓」退回幕僚複核（不直接污染 `AI_Calibration`）。

### 2. 四哨兵與爬蟲分工架構
* **新聞主力＋臨時急爬（`fetch_opinions.py`）：** GAS 每小時遠端觸發 `fetch_opinions.yml`，涵蓋 8 組 Google News 主題包＋12 家媒體＋PTT 房板（目前觀察模式）。
* **2A 議員盯哨（`fetch_2a_councilors.py`）：** Playwright 無頭免登入巡檢 61 位議員 Threads／FB，GAS 採 A/B 組錯開自動輪巡寫入 `Raw_Inbox`。
* **哨兵 1～3 號（MUSE ＋ Apify 2B）：** 海巡 1 號（`Target_Keywords`，上限 25 組）、盯梢 2 號（`Temp_Keywords`，全域上限 10 組／業務科借用單科上限 3 組）、跑腿 3 號（`Errand_Keywords`／`Errand_Raw_Feed` → `errand.html` 原始貼文牆）；Apify `fetch_threads_apify.py` 採嚴格空白分詞 AND 核對。
* **哨兵 4 號：長官趨勢雷達（MUSE 排程 ＋ Apify 即時補抓）：**
  * 首長點「立即搜尋」時，GAS 同步抓主流新聞並以 `target_mode=exec` 觸發 `fetch_threads_apify.yml`（支援獨立 `APIFY_TOKEN_EXEC`）補抓一次 Threads 寫入 `Exec_Raw_Feed`。
  * 後續由 **MUSE（哨兵 4 號）排程** 依 `Exec_Keywords` 定時巡檢寫回隔離區 `Exec_Raw_Feed`（B 欄 `keyword` 須與泡泡一字不差、C 欄固定 `social`、H 欄網址正規化去參數）。

### 3. 看板資料留存與退場規則（僅退場看板，不刪主庫）
* **綠燈案件：** 每日 09:15 排程（`autoResolveExpiredGreenCases`）檢查，滿 **3 個工作日**（72 工作小時，跳過六日與 `HOLIDAY_CALENDAR_ID` 假日，具 `fail_safe` 保護）自動結案 → 結案後留存 14 天退場。
* **紅／黃燈案件：** 未結案前常駐；結案後留存 14 天退場（星號追蹤者於重點看板留 7 天）。
* **首長已隱藏案件：** 隱藏紀錄保留 30 天自動清理；紅燈與「待發言人裁示」案件強制防呆不隱藏。
* **免派案／趨勢參考：** 收錄日起留存 7 天，於總覽底部摺疊呈現。
* **趨勢雷達隱藏文章：** 共用隱藏清單（`EXEC_RADAR_HIDDEN_JSON`）保留 7 天自動清理；改掉／刪除議題泡泡時，前端自動只顯示生效泡泡內之資料。

---

## 四、 Google Sheets 資料庫與 GAS 檔案架構（100% 分段實碼驗收）

* **主試算表（14 張分頁）：** `Pending_Opinions`（24 欄單主表）、`Cases_Main`（保留未啟用）、`Reviews_Log`（10 欄）、`Press_Releases`（17 欄）、`Urgent_Crawl_Log`（11 欄）、`Config_Log`（4 欄）、`Trash`（10 欄）、`Filtered_Log`（8 欄）、`AI_Calibration`（8 欄）、`Keywords_Config`（6 欄）、`Whitelist_Config`（7 欄）、`Redline_Config`（4 欄）、`Quick_Phrases`（5 欄）、`System_Meta`（4 欄）。
* **外部獨立中繼表（`地政局輿情_Muse_Staging`）：** `Target_Accounts`、`Raw_Inbox`（11 欄）、`Heartbeat_Log`（4 欄相容 5 欄）、`Target_Keywords`（5 欄）、`Temp_Keywords`（5 欄）、`Errand_Keywords`（10 欄）、`Errand_Raw_Feed`（10 欄）、`Exec_Keywords`（4 欄）、`Exec_Raw_Feed`（10 欄）。
* **GAS 8 支核心檔案：** `01_SetupAndSchema.gs`、`02_ConfigAndAuth.gs`、`03_GeminiAndCalibration.gs`（1,543 行，三金鑰池＋`gemini-3.8-flash`→`3.5-flash-lite` 降級鏈）、`04_IngestPipeline.gs`（4,306 行）、`04b_CaseMerge.gs`、`04c_CrawlerTriggers.gs`、`04d_StagingBridge.gs`、`05_WebAppRouter.gs`（4,304 行，v4.24_3，8 支 GET＋37 支 POST 路由與 14 支背景排程觸發器）。

---

## 五、 最近 5 個核心里程碑（v4.20 ～ v4.24）與待辦池

*(v4.19 以前之完整開發履歷已封存至 `HISTORY.md`)*

1. **【已完成｜v4.20 主庫資料修復與結構收斂】**
   * `repairMainSheetV420()` 歸位 `Keywords_Config` 同步詞、補齊 `Pending_Opinions` W/X 欄、統一「免派案（趨勢參考）」與校正 `AI_FALLBACK_DATE`。
2. **【已完成｜v4.21 ～ v4.22 新聞稿專搜、全站響應式字級與跑腿 3 號擴充】**
   * 新聞稿追蹤升級至 17 欄，支援即時專搜（`scanPressCoverageNow`）、誤抓露出人工刪除黑名單（`removePressExposure`）；導入 `icons.js` 全站三段響應式字級＋`A / A+ / A++`；`Errand_Keywords` 擴充至 10 欄。
3. **【已完成｜v4.23 哨兵 4 號：長官趨勢雷達】**
   * 新增 `Exec_Keywords` 與 `Exec_Raw_Feed`，整合主流媒體即時抓＋Apify Threads 補抓＋MUSE 哨兵 4 號排程、每日 06:45 自動晨報（`runExecMorningBrief`）與一鍵 AI 重點整理（雙層快取）。
4. **【已完成｜v4.24 全系統收尾與全實碼分段驗收】**
   * 新增 `SENIOR_KEYS_JSON` 6 位長官獨立碼與 `USER_PREF_*` 雲端記憶、方案 A 遮罩、`AUTO_DISPATCH_MODE`、`SENIOR_RADAR_ENABLED`、綠燈 3 工作日自動結案，以及業務科回報誤抓／綠燈自結／自主併案。
   * 修正 `errand.html`（v4.24_1）UTF-16 孤立代理對崩潰與 `sw.js`（v4.24_1）網路失敗保護。
   * 完成 `index.html`（v4.24_9）長官體驗升級與全站非同步按鈕防連點、`config.js`（v4.24）與 `staff.html`（v4.24_1）「其他」單位方案 A 實作、`05_WebAppRouter.gs`（v4.24_3）趨勢雷達共用隱藏清單，以及 `fetch_threads_apify.yml/.py`（v4.24）`TARGET_MODE=exec` 端到端打通。
   * 完成 `03`、`04`、`05`、`staff`、`review` 全實碼分段驗收，100% 對齊 `PROJECT_BRAIN.md` 與 `TECH_MAP.yaml`。
5. **【待辦池】**
   * **正式上線切換：** 將 `System_Meta.DRY_RUN_MODE` 由 `TRUE` 改為 `FALSE`，確認 `icons/` 6 張 PNG 就位與部署檔名去除開發尾綴。
   * **低優先整理：** 視需要替換 `staff.html`（L2309、L3615 等）與 `review.html`（L930、L944）殘留之原生 `window.confirm`／`window.prompt`、清理 `repairMainSheetV420` 一次性函式，以及評估 `04_IngestPipeline.gs` 拆檔。
