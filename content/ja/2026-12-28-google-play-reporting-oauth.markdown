---
layout: post
title: "Google Play クラッシュレポート読み取り専用 OAuth ガイド"
date: '2026-12-28 11:25:00 +0800'
tags:
  - Android
  - Google Play
  - OAuth
  - Python
permalink: /google-play-reporting-oauth
categories: Android
excerpt: >-
  macOS で OAuth Desktop app 認証情報と Google Play Developer Reporting API を使用し、指定した Android アプリの Crash、ANR、スタックトレースレポートをローカル JSON として取得するための読み取り専用 OAuth 設定ガイドです。
---

本ガイドは macOS、Terminal、およびインストール済みの `play-crash-to-jira` を対象としています。設定完了後、Google Play Developer Reporting API から指定した Android アプリの Crash、ANR、スタックトレースレポートをダウンロードし、ローカル JSON として保存できます。ダウンロード処理は Jira への書き込みを行いません。

**認証情報を作成する際は「OAuth Client ID → Desktop app」を選択してください。** 一般的な API キーでは、ユーザーに代わって非公開の Play レポートを読み取ることはできません。この手順ではブラウザ認証を直接利用するため、`gcloud`、ADC、サービスアカウントキー、Google Cloud の編集権限は不要です。

## 1. アカウントとアプリの確認

- [Google Play Console](https://play.google.com/console/) にアクセスし、ログイン中のアカウントで対象アプリを閲覧できることを確認します。「ユーザーと権限」で、そのアプリに対して少なくとも **View app information (read-only)** 権限があることを確認してください。1 つのアプリのみ読み取りを許可する場合は、管理者にアカウントの権限をそのアプリに限定してもらってください。
- Play 上で公開されているバージョンのパッケージ名（`applicationId`）を控えます。フレーバーによってパッケージ名が異なる場合があります。特定バージョンのみを調査する場合は、数値の `versionCode` も控えてください。
- Google Cloud プロジェクトは API の有効化と OAuth クライアントの作成に使用します。どのアプリを読み取れるかは、ログインアカウントの Play Console 権限によって決まります。ダウンロードコマンド内のパッケージ名は、その回のクエリ対象を限定するだけです。

## 2. Google Cloud プロジェクトの作成と API の有効化

1. [Google Cloud Console](https://console.cloud.google.com/projectcreate) で既存のプロジェクトを選択するか、`Play Crash Reporter` などの新しいプロジェクトを作成します。
2. [Google Play Developer Reporting API](https://console.cloud.google.com/apis/library/playdeveloperreporting.googleapis.com) を開き、ヘッダーで同じプロジェクトが選択されていることを確認します。
3. **Enable／有効にする** をクリックします。すでに **Manage／管理** と表示されている場合はそのまま進めます。有効化権限がない場合は、プロジェクト管理者に依頼してください。

## 3. OAuth 同意画面と読み取り専用スコープの設定

1. [Google Auth Platform](https://console.cloud.google.com/auth/overview) に移動します。初回設定時は **Get started** をクリックし、アプリ名、サポートメール、デベロッパー連絡先メールアドレスを入力します。
2. [Audience](https://console.cloud.google.com/auth/audience) でユーザーの種類を選択します。同じ Google Workspace 組織内で使用し選択可能な場合は **Internal** を、個人アカウントまたは組織外で使用する場合は **External** を選択します。
3. **External / Testing** の場合は、**Test users → Add users** に移動し、Play Console にログインする Google アカウントを追加して保存します。
4. [Data Access](https://console.cloud.google.com/auth/scopes) で **Add or remove scopes** を選択し、以下の唯一の必須スコープを検索または手動で追加して **Update** を押し、保存します。

```text
https://www.googleapis.com/auth/playdeveloperreporting
```

Google によるこの権限の説明は「See metrics and data about the apps in your Google Play Developer account」です。Play の指標とデータの読み取りを許可します。同意画面で Google Cloud データの編集、設定、削除を求められた場合はキャンセルし、セクション 6 のコマンドを使用しているか確認してください。

## 4. OAuth Client ID の作成と JSON のダウンロード

1. [Clients](https://console.cloud.google.com/auth/clients) を開き、**Create client** をクリックします。
2. **Application type** で **Desktop app** を選択し、名前には `Play Reports Desktop` などを入力します。レポートの対象は Android ですが、クライアントは PC 上の Python で実行されるため、必ず Desktop app を選択してください。
3. **Create** をクリックし、すぐに JSON をダウンロードします。ファイル名を `play-client.json` に変更し、現在のユーザーの「ダウンロード」フォルダに配置します。
4. Terminal で以下のコマンドを 1 行ずつ実行し、ファイル形式の確認と読み取り権限の制限を行います。チェックでは結果のみが表示され、キーは出力されません。

```bash
chmod 600 "$HOME/Downloads/play-client.json"
python3 -c 'import json,pathlib; d=json.loads((pathlib.Path.home()/"Downloads/play-client.json").read_text()); print("Desktop OAuth OK" if "installed" in d else "Desktop app クライアントを再作成してください")'
```

## 5. Python 環境の準備

Python 3.9 以上が必要です。以下では専用の仮想環境を作成し、パッケージのインストールとスクリプトの実行で同じ Python を使用するようにします。すでにインストール済みの場合はセクション 6 に進んでください。

```bash
python3 --version
python3 -m venv "$HOME/.venvs/play-reporting"
"$HOME/.venvs/play-reporting/bin/python" -m pip install "google-auth[requests]" google-auth-oauthlib
"$HOME/.venvs/play-reporting/bin/python" -c 'import google.auth, google_auth_oauthlib, requests; print("Python OK")'
```

## 6. 初回認証と直近 7 日間のレポート取得

まず `com.example.app` を実際の `applicationId` に置き換えてください。以下のコマンドは同じ Terminal ウィンドウ内で実行します。新しいウィンドウを開くたびに、最初の 3 つの変数を再設定する必要があります。

```bash
PY="$HOME/.venvs/play-reporting/bin/python"
SCRIPT="$HOME/.codex/skills/play-crash-to-jira/scripts/play.py"
APP="com.example.app"
OUT="$HOME/Downloads/$APP-crash-$(date +%Y%m%d-%H%M%S).json"
"$PY" "$SCRIPT" --login --package "$APP" --days 7 --out "$OUT"
```

1. 自動で開くブラウザで、セクション 1 で確認したアカウントを選択します。
2. クライアント名と Play 読み取り専用権限を確認してから同意します。ブラウザはローカルの `127.0.0.1` に戻りますので、完了するまで Terminal を開いたままにしてください。
3. Terminal に UTC の開始・終了時刻、issues 数、reports 数が表示されたら、以下のコマンドを実行して出力を検証します。

```bash
"$PY" -c 'import json,sys; d=json.load(open(sys.argv[1])); print(d["package"],d["start"],d["end"],len(d["errorIssues"]),len(d["errorReports"]))' "$OUT"
```

`errorIssues` は Play の問題グループ、`errorReports` は取得された明細です。明細数は実際の発生回数より少ない場合があります。クエリは直近の完了した 168 時間を対象とし、デフォルトですべてのバージョンを含みます。

## 7. 次回以降のダウンロードとアプリの切り替え

セクション 6 の `PY`、`SCRIPT`、`APP` をそのまま使用します。古いレポートを上書きしないよう、毎回新しいファイル名が生成されます。

```bash
OUT="$HOME/Downloads/$APP-crash-$(date +%Y%m%d-%H%M%S).json"
"$PY" "$SCRIPT" --package "$APP" --days 7 --out "$OUT"
```

特定のバージョンのみを調査する場合は、コマンドに `--version 123456` を追加し、サンプルの数値を実際の `versionCode` に置き換えてください。アプリを切り替える場合は、先に `APP` を変更してから本セクションを再実行します。Google アカウントを切り替える場合は、セクション 6 のログインコマンドを再実行すると現在のキャッシュが置き換わります。

## 8. よくある質問（トラブルシューティング）

| 現象 | 対処方法 |
|---|---|
| `gcloud` が `cloud-platform` を要求する、または画面に Edit、Configure、Delete が表示される | そのフローをキャンセルし、セクション 6 の読み取り専用ログインコマンドを使用してください。スコープの追加は不要です。 |
| `DefaultCredentialsError` または ADC が要求される | 古いスクリプトを使用していないか確認してください。現行スクリプトの `--help` には `--login` と `--package` が含まれます。 |
| `No module named google.auth` または `google_auth_oauthlib` | セクション 5 を再実行し、同じ仮想環境の Python を使ってスクリプトを実行してください。 |
| `play-client.json` が見つからない | ファイルが `~/Downloads` にあり、`.json` が二重になっていないこと、および Desktop app タイプであることを確認してください。 |
| `access_denied` または `403` | ログインアカウント、テストユーザー、組織ポリシー、API の有効化状態、および対象アプリの Play 読み取り専用権限を確認してください。 |
| `invalid_grant` または認証の失効 | `--login` を付けて再実行してください。External かつ Testing 状態の場合、この認証の refresh token は通常 7 日後に失効します。 |
| `FileExistsError` | `OUT` を再設定して新しいファイル名を生成してください。スクリプトは既存ファイルを上書きしません。 |
| Terminal に `dquote>` と表示される | `Ctrl+C` でキャンセルし、ダブルクォートが対になっていることを確認してコマンド全体を再コピーしてください。 |
| 成功したがデータがない | パッケージ名とクエリ期間を確認し、`--version` を外して比較してみてください。 |

## 9. 認証情報の保管と取り消し

| パス | 用途 |
|---|---|
| `~/Downloads/play-client.json` | OAuth クライアント設定。初回または再ログイン時に使用します。 |
| `~/.config/play-crash-to-jira/readonly.json` | ログイン後の個人認証キャッシュ（refresh token を含む）。 |
| `~/Downloads/<パッケージ名>-crash-<日時>.json` | レポートデータ。機密性の高いスタックトレース内容を含む場合があります。 |

認証情報や生のレポートを Git にコミットしたり、チャットや Jira に貼り付けたりしないでください。使用を停止する際は、[Google アカウントのサードパーティ接続](https://myaccount.google.com/connections) から該当クライアントを見つけてアクセス権を取り消し、ローカルの認証キャッシュを削除してください。ローカルファイルのみを削除しても Google 側の認証は取り消されません。

## 公式リファレンス

- [Play Developer Reporting API の有効化と権限](https://developers.google.com/play/developer/reporting/overview)
- [ErrorReport に必要な Play Console 権限](https://developers.google.com/play/developer/reporting/reference/rest/v1beta1/vitals.errors.reports)
- [Google OAuth 同意画面の設定](https://developers.google.com/workspace/guides/configure-oauth-consent)
- [Desktop app OAuth 認証情報の作成](https://developers.google.com/workspace/guides/create-credentials)
- [Google OAuth 2.0 スコープ](https://developers.google.com/identity/protocols/oauth2/scopes#playdeveloperreporting)
- [OAuth トークンの有効期限と失効条件](https://developers.google.com/identity/protocols/oauth2#expiration)
