####Slatanの設定

Slatan::Spirit.key = 'value'


|   | 内容 | デフォルト | 補足 |
| :--: | :-- | :--: | :-- |
| slack_token | RTM APIやWeb APIで使用するトークン |  | 環境変数[`SLATAN_SLACK_TOKEN`]でも設定可 |
| log_file_path | slatanが吐き出すログのパス | /tmp/slatan.log |  |
| log_level | 吐き出すログのレベル | debug | `debug < info < warn < error < fatal` |
| use_log | ログを吐くかどうか | true |  |
| pid_file_path | slatanデーモンのプロセスidを書いたファイルの場所 | /tmp/slatan.pid | 環境変数[`SLATAN_PID_FILE_PATH`]での設定を推奨 |
| ignore_bot_reply | botからのリプライを無視するか | true | falseにする場合はbot同士で無限に会話し合わないように注意 |
| ignore_self_message | 自分の発言を無視するか | true | falseにする場合は自分の発言に無限に反応しないように注意 |

