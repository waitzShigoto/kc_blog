---
layout: post
title: "Google Play 崩潰報告唯讀授權指南"
date: '2026-12-28 11:25:00 +0800'
tags:
  - Android
  - Google Play
  - OAuth
  - Python
permalink: /google-play-reporting-oauth
categories: Android
excerpt: >-
  在 macOS 上透過 OAuth Desktop app 憑證與 Google Play Developer Reporting API 取得指定 Android App 的 Crash、ANR 與堆疊報告，存為本機 JSON 的完整唯讀授權指南。
---

適用於 macOS、Terminal 與已安裝的 `play-crash-to-jira`。完成後可從 Google Play Developer Reporting API 下載指定 Android App 的 Crash、ANR 和堆疊報告，存為本機 JSON。下載流程不會寫入 Jira。

**建立憑證時選 OAuth Client ID → Desktop app。** 一般 API Key 無法代表使用者讀取私人 Play 報告。此流程直接使用瀏覽器授權，不需要 gcloud、ADC、服務帳戶金鑰或 Google Cloud 編輯權限。

## 1. 確認帳號與 App

- 到 [Google Play Console](https://play.google.com/console/) 確認登入帳號可查看目標 App。在「使用者和權限」確認至少具備該 App 的 **View app information (read-only)**。若只允許讀取一個 App，請管理員將帳號權限限於該 App。
- 記下 Play 上發行版本的套件名稱（applicationId）。不同 flavor 可能有不同套件名稱。只查某個版本時，另記下數字 versionCode。
- Google Cloud 專案用來啟用 API 和建立 OAuth 用戶端。可讀取哪些 App 由登入帳號的 Play Console 權限決定。下載指令中的套件名稱只限定這次查詢。

## 2. 建立 Google Cloud 專案並啟用 API

1. 在 [Google Cloud Console](https://console.cloud.google.com/projectcreate) 選用已有專案，或建立新專案，例如 `Play Crash Reporter`。
2. 開啟 [Google Play Developer Reporting API](https://console.cloud.google.com/apis/library/playdeveloperreporting.googleapis.com)，確認頁首選取同一個專案。
3. 點選 **Enable／啟用**。若已顯示 **Manage／管理**，即可繼續。若沒有啟用權限，請專案管理員協助。

## 3. 設定 OAuth 同意畫面與唯讀範圍

1. 進入 [Google Auth Platform](https://console.cloud.google.com/auth/overview)。初次設定點 **Get started**，填寫應用程式名稱、支援信箱及開發者聯絡信箱。
2. 在 [Audience](https://console.cloud.google.com/auth/audience) 選擇使用者範圍。同一 Google Workspace 組織內使用且可選時，選 **Internal**。個人帳號或跨組織使用選 **External**。
3. 若為 **External / Testing**，到 **Test users → Add users** 加入將登入 Play Console 的 Google 帳號並儲存。
4. 在 [Data Access](https://console.cloud.google.com/auth/scopes) 選 **Add or remove scopes**，搜尋或手動加入下列唯一需要的 scope，按 **Update** 並儲存。

```text
https://www.googleapis.com/auth/playdeveloperreporting
```

Google 對此權限的說明為「See metrics and data about the apps in your Google Play Developer account」。它允許讀取 Play 指標與資料。若授權畫面要求編輯、設定或刪除 Google Cloud 資料，請取消，確認使用第 6 節的指令。

## 4. 建立 OAuth Client ID 並下載 JSON

1. 開啟 [Clients](https://console.cloud.google.com/auth/clients)，點選 **Create client**。
2. 在 **Application type** 選 **Desktop app**，名稱可填 `Play Reports Desktop`。此用戶端由電腦上的 Python 執行，即使報告來自 Android，也要選 Desktop app。
3. 點選 **Create**，立即下載 JSON。將檔案重新命名為 `play-client.json`，放到目前使用者的「下載項目」資料夾。
4. 在 Terminal 逐行執行，確認檔案類型並限制讀取權限。檢查只會顯示結果，不會印出金鑰。

```bash
chmod 600 "$HOME/Downloads/play-client.json"
python3 -c 'import json,pathlib; d=json.loads((pathlib.Path.home()/"Downloads/play-client.json").read_text()); print("Desktop OAuth OK" if "installed" in d else "請重新建立 Desktop app 用戶端")'
```

## 5. 準備 Python 環境

使用 Python 3.9 以上。以下建立專用虛擬環境，確保安裝套件及執行腳本使用同一個 Python。已完成安裝可跳至第 6 節。

```bash
python3 --version
python3 -m venv "$HOME/.venvs/play-reporting"
"$HOME/.venvs/play-reporting/bin/python" -m pip install "google-auth[requests]" google-auth-oauthlib
"$HOME/.venvs/play-reporting/bin/python" -c 'import google.auth, google_auth_oauthlib, requests; print("Python OK")'
```

## 6. 首次授權並下載近七天報告

先將 `com.example.app` 替換為實際的 applicationId。以下命令在同一個 Terminal 視窗執行。每次開新視窗時需重新設定前三個變數。

```bash
PY="$HOME/.venvs/play-reporting/bin/python"
SCRIPT="$HOME/.codex/skills/play-crash-to-jira/scripts/play.py"
APP="com.example.app"
OUT="$HOME/Downloads/$APP-crash-$(date +%Y%m%d-%H%M%S).json"
"$PY" "$SCRIPT" --login --package "$APP" --days 7 --out "$OUT"
```

1. 在自動開啟的瀏覽器選擇第 1 節確認過的帳號。
2. 確認用戶端名稱及 Play 唯讀權限後再同意。瀏覽器會回到本機 127.0.0.1，完成前保持 Terminal 開啟。
3. Terminal 顯示 UTC 起訖、issues 和 reports 數量後，執行以下命令驗證輸出。

```bash
"$PY" -c 'import json,sys; d=json.load(open(sys.argv[1])); print(d["package"],d["start"],d["end"],len(d["errorIssues"]),len(d["errorReports"]))' "$OUT"
```

`errorIssues` 是 Play 問題群組，`errorReports` 是取得的明細。明細數可能少於實際異常次數。查詢涵蓋最近已完成的 168 小時，預設包含所有版本。

## 7. 日後下載及切換 App

沿用第 6 節的 PY、SCRIPT 和 APP。每次產生新檔名，避免覆寫舊報告。

```bash
OUT="$HOME/Downloads/$APP-crash-$(date +%Y%m%d-%H%M%S).json"
"$PY" "$SCRIPT" --package "$APP" --days 7 --out "$OUT"
```

只查特定版本時，在指令中加入 `--version 123456`，將範例數字換成實際 versionCode。切換 App 時先修改 APP，再重新執行本節。切換 Google 帳號時重新執行第 6 節的登入指令，會替換目前快取。

## 8. 常見問題

| 現象 | 處理方式 |
|---|---|
| gcloud 要求 cloud-platform 或畫面出現 Edit、Configure、Delete | 取消該流程，改用第 6 節的唯讀登入指令，不需要增加 scope。 |
| DefaultCredentialsError 或要求 ADC | 檢查是否使用舊版腳本。現行腳本的 --help 應包含 --login 與 --package。 |
| No module named google.auth 或 google_auth_oauthlib | 重跑第 5 節，使用同一個虛擬環境的 Python 執行腳本。 |
| 找不到 play-client.json | 確認檔案位於 ~/Downloads，未重複加上 .json，並確認為 Desktop app 類型。 |
| access_denied 或 403 | 確認登入帳號、測試使用者、組織政策、API 啟用狀態與該 App 的 Play 唯讀權限。 |
| invalid_grant 或授權失效 | 重新加 --login。External 且處於 Testing 時，此授權的 refresh token 通常在七天後失效。 |
| FileExistsError | 重新設定 OUT 產生新檔名，腳本不覆寫既有檔案。 |
| Terminal 顯示 dquote> | 按 Ctrl+C 取消，重新複製完整命令並確認雙引號成對。 |
| 成功但沒有資料 | 核對套件名稱與查詢期間，移除 --version 再比較。 |

## 9. 憑證保管與撤銷

| 路徑 | 用途 |
|---|---|
| `~/Downloads/play-client.json` | OAuth 用戶端設定，首次或重新登入時使用。 |
| `~/.config/play-crash-to-jira/readonly.json` | 登入後的個人授權快取，包含 refresh token。 |
| `~/Downloads/<套件名稱>-crash-<時間>.json` | 報告資料，可能包含敏感堆疊內容。 |

不要把憑證或原始報告提交到 Git，勿把憑證貼到聊天或 Jira。停止使用時，到 [Google 帳戶的第三方連結](https://myaccount.google.com/connections) 找到對應用戶端並撤銷存取，再清除本機授權快取。只刪除本機檔案不會撤銷 Google 端授權。

## 官方參考

- [Play Developer Reporting API 啟用與權限](https://developers.google.com/play/developer/reporting/overview)
- [ErrorReport 所需的 Play Console 權限](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.errors.reports)
- [Google OAuth 同意畫面設定](https://developers.google.com/workspace/guides/configure-oauth-consent)
- [建立 Desktop app OAuth 憑證](https://developers.google.com/workspace/guides/create-credentials)
- [Google OAuth 權限範圍](https://developers.google.com/identity/protocols/oauth2/scopes#playdeveloperreporting)
- [OAuth 權杖有效期限與失效條件](https://developers.google.com/identity/protocols/oauth2#expiration)
