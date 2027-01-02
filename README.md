## 導入方法

Paper・Spigot・Purpur 26.3で動作確認済みです。

1. `RosuStatus-0.1.0.jar` をサーバーの `plugins` フォルダに入れます。
2. サーバーを一度起動します。初回起動後に `plugins/RosuStatus/config.yml` が作成されます。
3. サーバーを停止し、`config.yml` を開いて監視先のサーバー名・ホスト・ポート・Discord Webhook URLを設定します。
4. サーバーをもう一度起動します。
5. `/rosustatus` で接続を確認できます。

停止通知を受け取るには、監視先とは別の、常時稼働していて監視先に接続できるサーバーにこのプラグインを入れてください。

## Discord Webhookの設定方法

Discordへの通知を利用するには、Discord Webhookの設定が必要です。

1. Discordで通知を受け取りたいサーバーを開きます。
2. 通知先にしたいテキストチャンネルの設定を開きます。
3. 「連携サービス」→「ウェブフック」を開きます。
4. 「新しいウェブフック」を作成します。
5. Webhookの名前と通知先チャンネルを設定します。
6. Webhook URLをコピーします。
7. "plugins/RosuStatus/config.yml" を開き、Discord Webhook URLの設定項目に貼り付けます。
8. ファイルを保存し、サーバーを再起動します。

設定完了後、RosuStatusからDiscordへ通知が送信されます。

## 注意事項

- Webhook URLは第三者に公開しないでください。
- Webhook URLが漏洩した場合は、Discord側で再生成してください。
## 制作者 / リンク

* 制作者: [Hijiri55](https://github.com/Hijiri55)
* ソースコード: [GitHub リポジトリ](https://github.com/Hijiri55/RosuStatus)

## ライセンス / License
このプラグインは [MIT License](LICENSE) のもとで公開されています（著作権表示を残せば、個人・商用サーバー問わず自由にご利用・改変いただけます）。

## Installation

Tested with Paper, Spigot, and Purpur 26.3.

1. Place `RosuStatus-0.1.0.jar` in the server's `plugins` folder.
2. Start the server once. The plugin creates `plugins/RosuStatus/config.yml` on first startup.
3. Stop the server, open `config.yml`, and set the target server name, host, port, and Discord Webhook URL.
4. Start the server again.
5. Run `/rosustatus` to check the connection.

To receive offline alerts, install the plugin on a separate, always-on server that can connect to the monitored server.

## Discord Webhook Setup

To receive notifications on Discord, you need to configure a Discord Webhook.

1. Open your Discord server.
2. Open the settings of the text channel where you want to receive notifications.
3. Navigate to "Integrations" → "Webhooks".
4. Create a new Webhook.
5. Set the Webhook name and notification channel.
6. Copy the Webhook URL.
7. Open "plugins/RosuStatus/config.yml" and paste the URL into the Discord Webhook URL setting.
8. Save the file and restart the server.

Once configured, RosuStatus will send notifications to your Discord channel.

## Important

- Do not share your Webhook URL with anyone.
- If your Webhook URL is exposed, regenerate it through Discord.

## License
This plugin is licensed under the [MIT License](LICENSE). You are free to use and modify it for both personal and commercial servers as long as you retain the copyright notice.
## Author / Links

* Developed by: [Hijiri55](https://github.com/Hijiri55)
* Source Code: [GitHub Repository](https://github.com/Hijiri55/RosuStatus)
