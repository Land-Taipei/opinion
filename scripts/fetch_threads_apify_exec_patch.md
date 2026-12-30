# `fetch_threads_apify.yml` 與 `fetch_threads_apify.py` 支援長官專用 `APIFY_TOKEN_EXEC` 補丁說明

## 1. GitHub Actions Secrets 設定
於 `Land-Taipei/opinion` → **Settings → Secrets and variables → Actions** 新增：
* **`APIFY_TOKEN_EXEC`**：長官專用的免費 Apify 帳號 Token（每月獨立 $5 額度，不與幕僚搶資源；若尚未設定，workflow 會自動退回使用 `APIFY_TOKEN`）。

## 2. `.github/workflows/fetch_threads_apify.yml` 補上 2 個 input 與環境變數
在 `on.workflow_dispatch.inputs` 補上：
```yaml
      target_mode:
        description: "目標模式 (staff 或 exec)"
        required: false
        default: "staff"
      notify_line:
        description: "完工是否推播 LINE (true 或 false)"
        required: false
        default: "true"
```
在執行 Python 的 step `env:` 區塊補上：
```yaml
        env:
          TARGET_MODE: ${{ github.event.inputs.target_mode || 'staff' }}
          NOTIFY_LINE: ${{ github.event.inputs.notify_line || 'true' }}
          APIFY_TOKEN: ${{ (github.event.inputs.target_mode == 'exec' && secrets.APIFY_TOKEN_EXEC != '') && secrets.APIFY_TOKEN_EXEC || secrets.APIFY_TOKEN }}
```

## 3. `scripts/fetch_threads_apify.py` 寫入分流
* 當 `os.getenv("TARGET_MODE") == "exec"` 時：
  1. 寫入 `Muse_Staging` 的 **`Exec_Raw_Feed`**（10 欄：`collected_at, keyword, 'social', 'Threads', author, title, content, url, published_at, '[熱門TOP｜讚X 留Y 轉Z]'`），不寫入 `Raw_Inbox`。
  2. 略過 `report_urgent_crawl_result` 的 LINE 推播（`NOTIFY_LINE == "false"`）。
