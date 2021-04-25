![image](https://user-images.githubusercontent.com/10437171/115146012-06b32480-a055-11eb-965d-1a21b55a1fea.png)

Starts a session in idle mode (blocking). When a new message arrives, it runs
the command [`notify-cmd`](./Configuration) defined in your configuration. By
default, it will execute the command:

```sh
notify-send "📫 Sender" "Subject"
```

You can integrate this command in any kind of service. For example, with
[`systemd`](https://en.wikipedia.org/wiki/Systemd):

```ini
# ~/.config/systemd/user/himalaya.service

[Unit]
Description=Himalaya new emails notifier

[Service]
ExecStart=himalaya idle
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```sh
systemctl --user enable himalaya.service
systemctl --user start  himalaya.service
```

*The idle mode is refreshed every 5 mins. If you loose your network connection,
the service will restart within 5 mins maximum.*

## Usage

```
himalaya idle

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information
```

For example:

```sh
himalaya idle
```
