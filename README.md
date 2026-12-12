# GetSwitchbotStatus

SwitchBot Open API v1.1 を使って、登録済みデバイスの状態を表示・操作するローカル向け Web アプリです。

## 機能

- デバイスの状態を 5 秒ごとに取得し、カード形式で表示します。
- 温湿度計の温度と湿度をグラフに表示します。履歴はブラウザ内に最大 30 件保持し、ページを再読み込みすると消えます。
- デバイスの種類に応じて、電源操作やエアコンの設定を行います。赤外線リモコンの Light は明るさも変更できます。
- SwitchBot API が返す物理デバイスと赤外線リモコンを表示します。
- Hub Mini などの Hub は、デバイス名・IDと登録済み赤外線リモコンの一覧を表示します。Hub のオンライン状態や Wi-Fi 情報は取得しません。
- カメラはデバイス一覧に表示します。カメラの状態や録画一覧は取得せず、Webhook で受信したイベントを表示します。イベントに HTTPS の画像 URL が含まれる場合は画像も表示します。

カメラの Webhook イベントはサーバーのメモリに最大 100 件保存します。サーバーを再起動すると記録は消えます。

## 必要なもの

- Node.js 18 以上と npm
- SwitchBot Open API の Token と Secret
- グラフを表示するブラウザからのインターネット接続（Chart.js を jsDelivr CDN から読み込みます）

## セットアップと起動

```sh
cd server
npm ci
cp .env.example .env
```

`server/.env` を開き、`SWITCHBOT_TOKEN` と `SWITCHBOT_SECRET` に SwitchBot アプリで取得した値を設定します。取得方法は [SwitchBot Open API v1.1 の公式文書](https://github.com/OpenWonderLabs/SwitchBotAPI) の「Getting Started」と「Authentication」を参照してください。その後、次のコマンドで起動します。

```sh
node server.js
```

ブラウザで <http://localhost:3000> を開きます。ポートを変更する場合は `server/.env` の `PORT` を設定してください。未設定時のポートは `3000` です。

`.env` には認証情報が含まれます。Git に登録したり、他人に共有したりしないでください。

## カメラ Webhook

Webhook を使うには、アプリを外部から到達できる HTTPS URL で公開し、SwitchBot の Webhook URL に次の URL を登録します。

```text
https://<公開ホスト>/api/webhooks/switchbot
```

`http://localhost:3000` は SwitchBot から到達できません。このアプリにはログイン認証がありません。インターネットに公開する場合は、リバースプロキシやネットワーク側で画面と API を保護してください。Webhook の受信先には SwitchBot から接続できる必要があるため、認証を設定する場合は `/api/webhooks/switchbot` を対象外にしてください。`/api/devices/:deviceId/commands` はデバイスを操作する API です。

Webhook の送信元は検証しません。公開 URL にアクセスできる相手は、`context.deviceMac` を含むイベントを登録できます。外部公開すると、第三者が偽のイベントを登録できます。

## API

| メソッド | パス | 説明 |
| --- | --- | --- |
| `GET` | `/api/devices` | デバイスと状態を取得します。 |
| `POST` | `/api/devices/:deviceId/commands` | デバイスにコマンドを送信します。リクエスト本文に `command` と任意の `parameter` を指定します。 |
| `POST` | `/api/webhooks/switchbot` | SwitchBot のカメラ Webhook を受信します。本文に `context.deviceMac` が必要です。 |
| `GET` | `/api/camera-events` | 受信したイベントを取得します。`deviceId` クエリを指定すると対象デバイスで絞り込みます。 |

コマンド API が受け付ける形式は次のとおりです。

- `turnOn`、`turnOff`、`brightnessUp`、`brightnessDown` は `parameter` を省略するか `default` にします。
- `setAll` は `温度,モード,風量,on/off` の形式で指定します。温度は 16〜30、モードは 0〜5、風量は 1〜4 です。

```json
{
  "command": "setAll",
  "parameter": "26,2,1,on"
}
```

## テスト

Node.js の `node:test` と `assert` で実行します。追加のテスト用パッケージは不要です。

```sh
cd server
npm test
```

## ライブラリとライセンス

| ライブラリ | 用途 | ライセンス |
| --- | --- | --- |
| [Express](https://github.com/expressjs/express) | Web サーバー | MIT |
| [Axios](https://github.com/axios/axios) | SwitchBot API 通信 | MIT |
| [dotenv](https://github.com/motdotla/dotenv) | 環境変数の読み込み | BSD-2-Clause |
| [Chart.js](https://github.com/chartjs/Chart.js) | 温湿度グラフ（jsDelivr CDN から読み込み） | MIT |

再配布する場合は、各ライブラリのライセンス条件を確認してください。間接依存パッケージのライセンスは `server/package-lock.json` で確認できます。このリポジトリには LICENSE ファイルがなく、リポジトリ自体の再利用条件は定めていません。

SwitchBot は Open API を個人利用向けとし、商用利用や大規模利用を禁止しています。該当する利用では SwitchBot に問い合わせてください。[SwitchBot Open API v1.1 の公式文書](https://github.com/OpenWonderLabs/SwitchBotAPI) の「Introduction」に利用条件、「Getting Started」「Authentication」に Token と Secret の取得・認証方法が記載されています。
