# waf

## 中文簡介

個人電腦版 WAF，以獨立視窗運行，界面可選中文或英文。程式載入每日 CVE 規則，並可從本項目的 GitHub Release 下載已簽名的規則更新。簽名或校驗不通過時，保留上一版規則。偵測到的入站攻擊請求會被阻擋，後端回覆若含敏感資料，會被阻擋回傳。

目前版本另外提供速率限制、簡易機器人檢查、本機瀏覽器驗證、IP 允許與阻擋清單、按國家或地區阻擋、公開 IP 信譽清單、在界面新增自訂規則，以及較多內置通用攻擊規則。速率限制、機器人檢查、國家阻擋與信譽清單預設關閉，可在防護頁開啟。

目前版本是 V1.3.2。完整攔截只轉送從外面主動連入的 TCP，本機 loopback 的 TCP 不會轉入 WAF。本機程式向外連線的回覆會留在原本的程式，不會被轉入 WAF，因此開啟完整攔截後，本機程式和 WAF 自己仍可聯網並下載簽名規則。如果透明攔截查不到原本目的地，會關閉該連線，不會改連預設後端。啟用完整攔截時仍會載入自訂 pf 規則，macOS 可能提示與 iCloud 私密轉送不相容。如果普通使用者讀不到 pf，不會把這次讀取失敗當成規則沒有生效，也不會因此一直彈出提示。目前版本會按 pf 要求的次序載入完整攔截規則。啟動後如果已勾選攔截所有入站 TCP，但 pf 規則沒有生效，會提示重新啟用。統計頁顯示本機所有網路介面的入站和出站，數字會自動轉成 K、M、G。圖表有時間戳並分成 12 份；滑鼠移到對應位置會顯示實際時間和統計數量。統計頁亦列出四項的程式 TOP 10：入站、出站、被阻擋的入站、被阻擋的出站，並以該程式自己的圖標表示。如果主視窗已經被銷毀，再次打開時會重新建立視窗，不會因為視窗已銷毀而彈出錯誤。

- 下載 macOS 版本（Apple Silicon 與 Intel）：[WAFPersonal-macos-V1.3.2.dmg](https://github.com/projectanybody/waf/releases/download/v0.1.0-macos-arm64/WAFPersonal-macos-V1.3.2.dmg)
- 每日規則：[rules/](https://github.com/projectanybody/waf/tree/main/rules)

## English Introduction

Personal WAF that runs in its own window, with a Chinese or English interface. It loads daily CVE rules and can download signed rule updates from this project's GitHub Release. If the signature or checksum fails, the previous rules are kept. Detected inbound attack requests are blocked, and backend responses that contain sensitive data are blocked before being returned.

The current version also adds rate limiting, simplified bot checks, a local browser challenge, IP allow and block lists, country or region blocking, public IP reputation lists, custom rules created in the interface, and more built-in generic attack rules. Rate limiting, bot checks, country blocking, and reputation lists are off by default and can be enabled on the Protection page.

The current version is V1.3.2. Full interception redirects only TCP connections that are started from outside this Mac. TCP on the local loopback is not redirected into the WAF. Replies to connections opened by programs on this Mac stay with those programs and are not redirected into the WAF, so with full interception enabled, local programs and the WAF itself can still connect and download signed rules. If the transparent intercept cannot find the original destination, it closes that connection instead of sending it to the default backend. Enabling full interception still loads custom pf rules, so macOS may say the software is incompatible with iCloud Private Relay. If the current user cannot read pf, that failed read is not treated as the rules being inactive, and it does not keep showing the prompt. The current version loads full interception rules in the order pf requires. After startup, if intercept all inbound TCP is selected but the pf rules are not in effect, it prompts to re-enable them. The statistics page shows ingress and egress for all local network interfaces. Large numbers are shown automatically as K, M, or G. The chart has timestamps and is divided into 12 parts. Moving the mouse to a position shows the actual time and the statistics. The statistics page also lists a program TOP 10 for ingress, egress, blocked ingress, and blocked egress, using each program's own icon. If the main window has already been destroyed, opening it again creates a new window instead of showing an error about the destroyed window.

- Download for macOS (Apple Silicon and Intel): [WAFPersonal-macos-V1.3.2.dmg](https://github.com/projectanybody/waf/releases/download/v0.1.0-macos-arm64/WAFPersonal-macos-V1.3.2.dmg)
- Daily rules: [rules/](https://github.com/projectanybody/waf/tree/main/rules)
