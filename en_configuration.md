####Configuration of Slatan.

Slatan::Spirit._key_ = 'value'


|   | content | default | supplementation |
| :--: | :-- | :--: | :-- |
| slack_token | Token to use RTM API and Web API |  | You can also set environment variable [`SLATAN_SLACK_TOKEN`] |
| log_file_path | Path of slatan's log | /tmp/slatan.log |  |
| log_level | Level of slatan's log | debug | `debug < info < warn < error < fatal` |
| use_log | Whether use log or not | true |  |
| pid_file_path | Path of file written process id of slatan's daemon | /tmp/slatan.pid | Recommend that set using environment variable [`SLATAN_PID_FILE_PATH`] |
| ignore_bot_reply | Whether ignore reply from bot user | true | notice: Be careful infinite conversation with one's fellow bot users if you set `false` |
| ignore_self_message | Whether ignore the self message | true | notice: Be careful infinite reaction to the self message if you set `false` |

