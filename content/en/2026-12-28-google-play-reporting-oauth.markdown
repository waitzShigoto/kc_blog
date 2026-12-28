---
layout: post
title: "Google Play Crash Reporting Read-Only OAuth Guide"
date: '2026-12-28 11:25:00 +0800'
tags:
  - Android
  - Google Play
  - OAuth
  - Python
permalink: /google-play-reporting-oauth
categories: Android
excerpt: >-
  A complete read-only OAuth setup guide for macOS to download Crash, ANR, and stack trace reports for an Android app from the Google Play Developer Reporting API as local JSON.
---

This guide applies to macOS, Terminal, and an installed `play-crash-to-jira` setup. Once completed, you can download Crash, ANR, and stack trace reports for a specified Android app from the Google Play Developer Reporting API and save them as local JSON. The download process does not write to Jira.

**Select OAuth Client ID → Desktop app when creating credentials.** A standard API key cannot read private Play reports on behalf of a user. This flow uses browser-based authorization directly and does not require `gcloud`, ADC, service account keys, or Google Cloud edit permissions.

## 1. Verify Account and App

- Go to [Google Play Console](https://play.google.com/console/) and confirm the signed-in account can view the target app. Under **Users and permissions**, ensure the account has at least **View app information (read-only)** for that app. If access should be restricted to a single app, ask an administrator to scope the account's permissions to that app.
- Note the package name (`applicationId`) of the published version on Play. Different flavors may have different package names. If querying a specific release, also note its numeric `versionCode`.
- The Google Cloud project is used to enable the API and create the OAuth client. Which apps can be read is determined by the Play Console permissions of the signed-in account. The package name in the download command only scopes that specific query.

## 2. Create a Google Cloud Project and Enable the API

1. In [Google Cloud Console](https://console.cloud.google.com/projectcreate), select an existing project or create a new one, such as `Play Crash Reporter`.
2. Open [Google Play Developer Reporting API](https://console.cloud.google.com/apis/library/playdeveloperreporting.googleapis.com) and confirm the same project is selected in the header.
3. Click **Enable**. If it already shows **Manage**, you can proceed. If you lack permission to enable APIs, ask a project administrator for help.

## 3. Configure the OAuth Consent Screen and Read-Only Scope

1. Go to [Google Auth Platform](https://console.cloud.google.com/auth/overview). For initial setup, click **Get started** and fill in the app name, support email, and developer contact email.
2. In [Audience](https://console.cloud.google.com/auth/audience), choose the user type. Select **Internal** if using within the same Google Workspace organization and available; select **External** for personal accounts or cross-organization use.
3. If using **External / Testing**, go to **Test users → Add users**, add the Google account that will sign in to Play Console, and save.
4. In [Data Access](https://console.cloud.google.com/auth/scopes), click **Add or remove scopes**, search for or manually add the single required scope below, click **Update**, and save.

```text
https://www.googleapis.com/auth/playdeveloperreporting
```

Google describes this permission as "See metrics and data about the apps in your Google Play Developer account." It allows reading Play metrics and data. If the consent screen asks to edit, configure, or delete Google Cloud data, cancel and verify you are using the command in Section 6.

## 4. Create an OAuth Client ID and Download JSON

1. Open [Clients](https://console.cloud.google.com/auth/clients) and click **Create client**.
2. Under **Application type**, select **Desktop app** and name it something like `Play Reports Desktop`. Even though the reports come from Android, the client is executed by Python on your computer, so you must choose Desktop app.
3. Click **Create** and download the JSON immediately. Rename the file to `play-client.json` and place it in your user's `Downloads` folder.
4. Run the following commands line by line in Terminal to verify the file type and restrict read permissions. The check only prints the result and will not output any keys.

```bash
chmod 600 "$HOME/Downloads/play-client.json"
python3 -c 'import json,pathlib; d=json.loads((pathlib.Path.home()/"Downloads/play-client.json").read_text()); print("Desktop OAuth OK" if "installed" in d else "Please recreate a Desktop app client")'
```

## 5. Prepare the Python Environment

Python 3.9 or higher is required. The following creates a dedicated virtual environment so package installation and script execution use the same Python binary. If already installed, skip to Section 6.

```bash
python3 --version
python3 -m venv "$HOME/.venvs/play-reporting"
"$HOME/.venvs/play-reporting/bin/python" -m pip install "google-auth[requests]" google-auth-oauthlib
"$HOME/.venvs/play-reporting/bin/python" -c 'import google.auth, google_auth_oauthlib, requests; print("Python OK")'
```

## 6. First-Time Authorization and Downloading the Last 7 Days of Reports

Replace `com.example.app` with your actual `applicationId`. Run the following commands in the same Terminal window. You will need to re-set the first three variables whenever you open a new window.

```bash
PY="$HOME/.venvs/play-reporting/bin/python"
SCRIPT="$HOME/.codex/skills/play-crash-to-jira/scripts/play.py"
APP="com.example.app"
OUT="$HOME/Downloads/$APP-crash-$(date +%Y%m%d-%H%M%S).json"
"$PY" "$SCRIPT" --login --package "$APP" --days 7 --out "$OUT"
```

1. In the browser window that opens automatically, select the account verified in Section 1.
2. Confirm the client name and Play read-only permission before granting access. The browser will redirect back to `127.0.0.1`—keep Terminal open until it finishes.
3. After Terminal displays the UTC start/end times, issues count, and reports count, run the following command to verify the output.

```bash
"$PY" -c 'import json,sys; d=json.load(open(sys.argv[1])); print(d["package"],d["start"],d["end"],len(d["errorIssues"]),len(d["errorReports"]))' "$OUT"
```

`errorIssues` represents Play issue groups, and `errorReports` represents the fetched detail records. The number of detail records may be fewer than the actual occurrence count. The query covers the most recent completed 168 hours and includes all versions by default.

## 7. Subsequent Downloads and Switching Apps

Reuse `PY`, `SCRIPT`, and `APP` from Section 6. A new filename is generated each time to avoid overwriting older reports.

```bash
OUT="$HOME/Downloads/$APP-crash-$(date +%Y%m%d-%H%M%S).json"
"$PY" "$SCRIPT" --package "$APP" --days 7 --out "$OUT"
```

To query a specific version only, add `--version 123456` to the command, replacing the example number with the actual `versionCode`. To switch apps, update `APP` first and re-run this section. To switch Google accounts, re-run the login command in Section 6, which replaces the current cache.

## 8. Troubleshooting

| Symptom | Resolution |
|---|---|
| `gcloud` asks for `cloud-platform` or screen shows Edit, Configure, Delete | Cancel that flow and use the read-only login command in Section 6 instead; no extra scopes are needed. |
| `DefaultCredentialsError` or ADC requested | Check if an older script is being used. The current script's `--help` should include `--login` and `--package`. |
| `No module named google.auth` or `google_auth_oauthlib` | Re-run Section 5 and execute the script using Python from the same virtual environment. |
| `play-client.json` not found | Confirm the file is in `~/Downloads`, does not have a duplicate `.json` extension, and is a Desktop app client. |
| `access_denied` or `403` | Verify the signed-in account, test users, organization policies, API enablement, and Play read-only permission for the app. |
| `invalid_grant` or expired authorization | Re-run with `--login`. When External is in Testing status, the refresh token typically expires after 7 days. |
| `FileExistsError` | Re-set `OUT` to generate a new filename; the script does not overwrite existing files. |
| Terminal shows `dquote>` | Press `Ctrl+C` to cancel, then re-copy the full command and ensure double quotes are paired. |
| Succeeded but no data returned | Double-check the package name and query window, and try removing `--version` to compare. |

## 9. Credential Storage and Revocation

| Path | Purpose |
|---|---|
| `~/Downloads/play-client.json` | OAuth client configuration, used on first login or re-login. |
| `~/.config/play-crash-to-jira/readonly.json` | Personal authorization cache after login, including the refresh token. |
| `~/Downloads/<package-name>-crash-<timestamp>.json` | Report data, which may contain sensitive stack trace details. |

Do not commit credentials or raw reports to Git, and do not paste credentials into chat or Jira. When you stop using this setup, go to [Google Account Third-Party Connections](https://myaccount.google.com/connections), locate the corresponding client, revoke access, and delete the local authorization cache. Deleting only the local files does not revoke authorization on Google's side.

## Official References

- [Play Developer Reporting API Setup and Permissions](https://developers.google.com/play/developer/reporting/overview)
- [Play Console Permissions Required for ErrorReport](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.errors.reports)
- [Configure the OAuth Consent Screen](https://developers.google.com/workspace/guides/configure-oauth-consent)
- [Create Desktop App OAuth Credentials](https://developers.google.com/workspace/guides/create-credentials)
- [Google OAuth 2.0 Scopes](https://developers.google.com/identity/protocols/oauth2/scopes#playdeveloperreporting)
- [OAuth Token Expiration](https://developers.google.com/identity/protocols/oauth2#expiration)
