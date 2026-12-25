## 導入方法

Paper・Spigot・Purpur 26.3で動作確認済みです。

1. `RosuStatus-0.1.0.jar` をサーバーの `plugins` フォルダに入れます。
2. サーバーを一度起動します。初回起動後に `plugins/RosuStatus/config.yml` が作成されます。
3. サーバーを停止し、`config.yml` を開いて監視先のサーバー名・ホスト・ポート・Discord Webhook URLを設定します。
4. サーバーをもう一度起動します。
5. `/rosustatus` で接続を確認できます。

停止通知を受け取るには、監視先とは別の、常時稼働していて監視先に接続できるサーバーにこのプラグインを入れてください。

Discord Webhook URLは秘密情報です。公開ページには載せないでください。

## Installation

Tested with Paper, Spigot, and Purpur 26.3.

1. Place `RosuStatus-0.1.0.jar` in the server's `plugins` folder.
2. Start the server once. The plugin creates `plugins/RosuStatus/config.yml` on first startup.
3. Stop the server, open `config.yml`, and set the target server name, host, port, and Discord Webhook URL.
4. Start the server again.
5. Run `/rosustatus` to check the connection.

To receive offline alerts, install the plugin on a separate, always-on server that can connect to the monitored server.

The Discord Webhook URL is private. Do not include it on a public page.
