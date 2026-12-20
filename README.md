# waf

## 中文簡介

個人電腦版 WAF：載入每日 CVE 正則規則（啟動時載入、每 60 秒檢查變更、每日重新載入），並可從本項目的 GitHub Release 下載已簽名的規則更新（啟動時檢查一次，之後每 6 小時再檢查；簽名或校驗不通過時保留上一版規則）。偵測到的入站攻擊請求會被自動阻擋，符合 CVE 阻擋規則的請求也會被阻擋；後端回覆若含敏感資料（例如密碼、私鑰、API 金鑰、姓名、生日、證件號碼等），會被阻擋回傳。另提供網頁後台及設定頁，可選擇中文或英文界面。

- 下載 macOS（Apple Silicon）版本：[WAFPersonal-macos-arm64.dmg](https://github.com/projectanybody/waf/releases/download/v0.1.0-macos-arm64/WAFPersonal-macos-arm64.dmg)
- 每日規則：[rules/](https://github.com/projectanybody/waf/tree/main/rules)

## English Introduction

Personal WAF that loads daily CVE regex rules (at startup, checking for changes every 60 seconds and reloading daily), and can download signed rule updates from this project's GitHub Release (checked at startup and every 6 hours; if the signature or checksum fails, the previous rules are kept). Detected inbound attack requests are blocked automatically, and requests matching a CVE blocking rule are blocked as well. Outgoing backend responses that contain sensitive data (such as passwords, private keys, API keys, names, dates of birth, or ID document numbers) are blocked before being returned. It includes a web dashboard and a settings page where the interface language can be set to Chinese or English.

- Download for macOS (Apple Silicon): [WAFPersonal-macos-arm64.dmg](https://github.com/projectanybody/waf/releases/download/v0.1.0-macos-arm64/WAFPersonal-macos-arm64.dmg)
- Daily rules: [rules/](https://github.com/projectanybody/waf/tree/main/rules)
