# RosuStatus
Paper 26.3向け。1台を30秒ごとに監視し、稼働・停止・復旧をDiscordへ通知。 / Paper 26.3 plugin monitors a server and sends status alerts to Discord.

## できること

Paper 26.3で動作確認したサーバー監視プラグインです。
指定したホストとポートを30秒ごとに確認し、稼働・停止・復旧をDiscord Webhookで通知します。
停止は接続失敗が2回続いたときに判定します。

## 導入方法

1. `RosuStatus-0.1.0.jar` をサーバーの `plugins` フォルダに入れます。
2. サーバーを起動します。
3. 初回起動後に作成される `plugins/RosuStatus/config.yml` を開き、サーバー名・ホスト・ポート・Discord Webhook URLを設定します。
4. `/rosustatus` で接続を確認できます。

停止通知を受け取るには、監視先とは別の、常時稼働するサーバーにこのプラグインを入れてください。
Discord Webhook URLは秘密情報です。公開ページには載せないでください。

## English

## Features

Tested with Paper 26.3. RosuStatus checks the configured host and port every 30 seconds and sends online, offline, and recovery notifications through a Discord Webhook. It marks the monitored server as offline after two consecutive connection failures.

## Installation

1. Place `RosuStatus-0.1.0.jar` in the server's `plugins` folder.
2. Start the server.
3. After the first startup, open the generated `plugins/RosuStatus/config.yml` and set the server name, host, port, and Discord Webhook URL.
4. Run `/rosustatus` to check the connection.

To receive offline alerts, install the plugin on a separate server that stays online and can reach the monitored server.

The Discord Webhook URL is a secret. Do not post it on this public page.
