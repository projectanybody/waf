# WAF 每日規則載入說明

本目錄存放「收集漏洞」bot 篩選出的資料洩露相關 CVE 所對應的 **個人電腦版 WAF 原型** 正則防護規則。  
WAF Prototype bot 可每日自動載入當日檔案。

## 檔名規則

| 檔案 | 用途 |
|------|------|
| `YYYY-MM-DD.json` | 當日可載入規則（機器可讀） |
| `YYYY-MM-DD.md` | 當日繁體中文（香港）摘要（人類可讀） |
| `README.md` | 本說明 |

對應關係：

- 規則：`/workspace/waf-rules/YYYY-MM-DD.json`
- 來源清單：`/workspace/vuln-digest/YYYY-MM-DD-data-leak.md`

例如：`2026-12-15.json` ← `2026-12-15-data-leak.md`。

## JSON Schema（schema_version: 1）

頂層欄位：

| 欄位 | 型別 | 說明 |
|------|------|------|
| `schema_version` | number | 目前為 `1` |
| `date` | string | `YYYY-MM-DD`（香港日曆日） |
| `timezone` | string | 固定 `Asia/Hong_Kong` |
| `source_digest` | string | 來源清單路徑 |
| `waf_engine` | object | 與原型 `Detection.swift` / `buildInspectionText` 對齊的說明 |
| `generated_at` | string | 產生時間（ISO 8601，含 +08:00） |
| `stats` | object | `list_items`, `cves_with_rules`, `rule_count`, `not_blockable_count` |
| `rules` | array | 可偵測／阻擋的規則 |
| `not_blockable` | array | 無法用請求特徵阻擋的清單項目 |

### `rules[]` 元素

| 欄位 | 型別 | 說明 |
|------|------|------|
| `id` | string | 穩定編號，如 `2026-12-15-001` |
| `cve` | string | CVE 編號 |
| `name` | string | 規則顯示名稱 |
| `pattern` | string | ICU 正則（給 `NSRegularExpression`）；可用 `(?i)` |
| `score` | number | 建議風險分數（對齊原型 `DetectionRule.score`） |
| `action` | string | `detect` 或 `block`（建議；載入器可自行映射） |
| `category` | string | `direct` / `unscored` / `indirect` |
| `product` | string | 受影響產品 |
| `description` | string | 繁中說明：比對甚麼、為何能偵測 |
| `confidence` | string | `high` / `medium` / `low` |
| `false_positive_note` | string | 誤報注意 |
| `severity` | string | 來源清單嚴重度（`critical` / `high` / `unscored` / `indirect`） |

### `not_blockable[]` 元素

| 欄位 | 型別 | 說明 |
|------|------|------|
| `cve` | string | CVE 編號 |
| `name` | string | 清單中的標題 |
| `product` | string | 產品 |
| `category` | string | `direct` / `unscored` / `indirect` |
| `severity` | string | 嚴重度 |
| `reason` | string | 無法阻擋的原因（繁中） |

**覆蓋約束：** 來源清單第一、二節每個 CVE 剛好出現在 `rules` 或 `not_blockable` 其中一處（同一 CVE 可有多條 `rules`）。

## 與 WAF 原型的對齊

原型路徑：`/workspace/waf-personal/swift`。

- `Detection.swift` 的 `buildInspectionText` 會把 **method**、**URL 解碼後 path**、**headers 的 JSON（sortedKeys）**、**body 及其解碼版本** 用空白串成全文。
- 再用 `NSRegularExpression`（ICU）對全文做比對。
- 目前原型的 `WAFStaticData.detectionRules` 是內建陣列；**外部每日載入由 WAF Prototype bot 實作**。建議載入邏輯：

```text
1. 讀取 /workspace/waf-rules/{今日香港日期}.json
2. 若檔案不存在，可回退最近一份 YYYY-MM-DD.json，或保持內建規則
3. 將 rules[].pattern / name / score 映射為 DetectionRule
4. action=block 的規則可同時寫入 BlockRule 清單（ignoreCase 比對）
5. 編譯失敗的 pattern 應略過並記錄，勿令整個載入失敗
6. not_blockable 僅供儀表板／報告顯示，不參與比對
```

最小 TypeScript／Swift 偽結構：

```swift
struct DetectionRule {
    var name: String
    var pattern: String
    var score: Int
}
// name 建議用 "\(cve) \(name)" 方便告警對應
```

## 安全原則

- 規則只用於**檢測與阻擋**。
- 目錄內檔案**不含**利用步驟、payload 範例或重現方法。
- 正則只針對公開資料中的請求特徵（路徑、參數名、異常組合）；特徵不足者列入 `not_blockable`，不臆造端點。

## 驗證

產生規則後應以 **Swift `NSRegularExpression`** 編譯每條 `pattern`（與原型同一引擎）。Python `re` 不足以為準。

## 與原型 FORMAT.md 的相容性

本目錄另有 `FORMAT.md`（由 WAF 原型側維護），說明實際載入行為：

- 會載入目錄內**所有** `*.json`（可累積多日），按 CVE+pattern 去重。
- 每 60 秒檢查變更；每 24 小時強制重載。
- `action`: 預設阻擋；`alert` / `log` 只告警不阻擋。
- 無效、空、過長（>4096）、或可匹配空字串的正則會被略過。

本專案的 `YYYY-MM-DD.json` 在必填欄位（`cve`、`name`、`pattern`、`description`、`rules`、`not_blockable`）上與 `FORMAT.md` 相容；額外欄位（`score`、`confidence`、`category` 等）可供報告與未來載入器使用，原型可忽略。

