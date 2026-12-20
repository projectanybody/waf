# WAF CVE 規則檔格式（/workspace/waf-rules/）

製作WAF Patching 每日把篩選出的 CVE 寫成正則規則，放在這個目錄。Swift 版個人 WAF 會：

- 啟動時載入；
- 每 60 秒檢查目錄內容（目錄與各 `*.json` 的修改時間和大小），有變更就重新載入，不用重新編譯或重啟；
- 另外每 24 小時強制重新載入一次。

目錄不存在不算錯誤。目錄內**所有 `*.json` 檔案**都會載入（每日檔案可以累積），並按「CVE + pattern」去重。以 `.` 開頭的檔案會略過，所以可以用暫存檔寫好後再改名成 `.json`，避免讀到寫到一半的檔案。

## 建議格式

```json
{
  "generated_at": "2026-12-16T03:00:00+08:00",
  "source": "製作WAF Patching",
  "rules": [
    {
      "cve": "CVE-YYYY-NNNNN",
      "name": "規則名稱",
      "pattern": "正則表達式",
      "description": "這條規則阻擋甚麼"
    }
  ],
  "not_blockable": [
    {
      "cve": "CVE-YYYY-NNNNN",
      "name": "名稱",
      "reason": "無法從請求特徵阻擋的原因（例如需要本機修補）"
    }
  ]
}
```

- `rules`：會阻擋請求的規則。每條包括 `cve`、`name`、`pattern`、`description`。
- `not_blockable`：無法從請求特徵阻擋的 CVE。只在後台列出，不會阻擋任何請求。

## 可接受的變體

- 頂層可以直接是陣列：`[ {"cve": "...", "pattern": "..."}, ... ]`
- 頂層也可以是單一規則物件（含 `pattern` 或 `regex`）。
- 規則陣列的鍵名：`rules`（建議），也接受 `cve_rules`、`items`、`signatures`。
- CVE 欄位：`cve` 或 `cve_id`（也接受 `id`）。
- 正則欄位：`pattern` 或 `regex`；也可以是字串陣列，每個正則成為一條規則。
- 說明欄位：`description`（也接受 `desc`）。
- 無法阻擋的 CVE 清單鍵名：`not_blockable`（建議），也接受 `unblockable`、`cannot_block`；項目可以是 CVE 字串或物件。
- 可選欄位：
  - `"enabled": false`：不載入這條規則。
  - `"blockable": false`：當作無法阻擋的 CVE 列出，不阻擋。
  - `"action"`：`"block"` 或省略 = 匹配即阻擋；`"detect"` / `"alert"` / `"log"` / `"monitor"` = 只寫偵查日誌，不阻擋（製作WAF Patching 的 `YYYY-MM-DD.json` 使用 `block` 與 `alert`）；`"none"` / `"disabled"` = 不載入。
  - `"case_insensitive": true/false` 或 `"flags": "i"`：明確指定是否忽略大小寫。

## 匹配方式

- 對內建規則使用的同一份解碼檢查文字（`DetectionEngine.buildInspectionText`：方法、路徑、標頭、內容，含最多 3 輪 URL 解碼）進行匹配。
- 預設**不區分大小寫**。如果正則本身含有大小寫旗標（例如 `(?i)`、`(?-i)`、`(?-i:...)`），或規則指定了 `case_insensitive` / `flags`，則按規則本身處理。
- 正則語法是 ICU（Swift `NSRegularExpression`），大致相容 PCRE；請避免 PCRE 專有寫法。
- `action=block`（或未指定 action）的 CVE 規則匹配即回 403 阻擋，阻擋日誌的 `vulnerability` 欄位記錄 CVE 編號。
- `action=detect/alert` 的規則匹配時只記錄偵查日誌（`vulnerability` 為「CVE 編號（僅偵測）」），請求照常轉發；但若同一請求同時觸發內建攻擊檢測（分數 ≥ 50），仍會被自動阻擋。

## 製作WAF Patching 的實際檔案

`/workspace/waf-rules/YYYY-MM-DD.json`（schema_version 1，詳見同目錄 `README.md`）是頂層物件，含 `rules` 陣列（欄位 `cve`、`name`、`pattern`、`description`、`action` 等）和 `not_blockable` 陣列，符合上述格式，可直接載入。`.md`、`README.md` 等非 `.json` 檔案不會被載入。

## 錯誤處理

- 正則無效、為空、過長（> 4096 字元）、缺少 pattern，或可以匹配空字串（會阻擋所有請求）的規則會被略過，並記錄在後台「載入問題」和標準輸出。
- JSON 無法解析或檔案無法讀取時，WAF 不會當機，並**保留該檔案上次成功載入的規則**。
- 檔案被刪除（或目錄被刪除）時，該檔案的規則會從已載入規則中移除；檔案被替換時，以新內容為準。

後台 `/dashboard` 的「CVE 規則（每日自動載入）」區塊顯示已載入的 CVE、名稱、說明、來源檔案，以及最後成功更新時間（香港時間）。
