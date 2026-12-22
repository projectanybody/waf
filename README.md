# waf

## 中文簡介

個人電腦版 WAF，以獨立視窗運行，界面可選中文或英文。程式載入每日 CVE 規則，並可從本項目的 GitHub Release 下載已簽名的規則更新。簽名或校驗不通過時，保留上一版規則。偵測到的入站攻擊請求會被阻擋，後端回覆若含敏感資料，會被阻擋回傳。

目前版本另外提供速率限制、簡易機器人檢查、本機瀏覽器驗證、IP 允許與阻擋清單、按國家或地區阻擋、公開 IP 信譽清單、在界面新增自訂規則，以及較多內置通用攻擊規則。速率限制、機器人檢查、國家阻擋與信譽清單預設關閉，可在防護頁開啟。

目前版本是 V1.3。如果普通使用者讀不到 pf，不會把這次讀取失敗當成規則沒有生效，也不會因此一直彈出提示。目前版本會按 pf 要求的次序載入完整攔截規則。啟動後如果已勾選攔截所有入站 TCP，但 pf 規則沒有生效，會提示重新啟用。統計頁顯示本機所有網路介面的 Ingress 和 Egress，圖表有時間戳並分成 12 份；滑鼠移到對應位置會顯示實際時間和統計數量。

- 下載 macOS 版本（Apple Silicon 與 Intel）：[WAFPersonal-macos-V1.3.dmg](https://github.com/projectanybody/waf/releases/download/v0.1.0-macos-arm64/WAFPersonal-macos-V1.3.dmg)
- 每日規則：[rules/](https://github.com/projectanybody/waf/tree/main/rules)

## English Introduction

Personal WAF that runs in its own window, with a Chinese or English interface. It loads daily CVE rules and can download signed rule updates from this project's GitHub Release. If the signature or checksum fails, the previous rules are kept. Detected inbound attack requests are blocked, and backend responses that contain sensitive data are blocked before being returned.

The current version also adds rate limiting, simplified bot checks, a local browser challenge, IP allow and block lists, country or region blocking, public IP reputation lists, custom rules created in the interface, and more built-in generic attack rules. Rate limiting, bot checks, country blocking, and reputation lists are off by default and can be enabled on the Protection page.

The current version is V1.3. If the current user cannot read pf, that failed read is not treated as the rules being inactive, and it does not keep showing the prompt. The current version loads full interception rules in the order pf requires. After startup, if intercept all inbound TCP is selected but the pf rules are not in effect, it prompts to re-enable them. The statistics page shows Ingress and Egress for all local network interfaces. The chart has timestamps and is divided into 12 parts. Moving the mouse to a position shows the actual time and the statistics.

- Download for macOS (Apple Silicon and Intel): [WAFPersonal-macos-V1.3.dmg](https://github.com/projectanybody/waf/releases/download/v0.1.0-macos-arm64/WAFPersonal-macos-V1.3.dmg)
- Daily rules: [rules/](https://github.com/projectanybody/waf/tree/main/rules)
