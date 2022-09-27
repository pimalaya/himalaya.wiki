![image](https://user-images.githubusercontent.com/10437171/115146012-06b32480-a055-11eb-965d-1a21b55a1fea.png)

Starts a session in idle mode (blocking). When a new message arrives, it runs
the command [`notify-cmd`](./Configuration) defined in your configuration. By
default, it will execute the command:

```sh
notify-send "📫 <sender>" "<subject>"
```

You can integrate this command in any kind of service. For example, with
[`systemd`](https://en.wikipedia.org/wiki/Systemd):

```ini
# ~/.config/systemd/user/himalaya.service

[Unit]
Description=Himalaya new messages notifier
After=network.target

[Service]
ExecStart=himalaya notify
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
```

```sh
systemctl --user enable himalaya.service
systemctl --user start  himalaya.service
```

## Usage

```
himalaya notify [OPTIONS]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -k, --keepalive <SECS>    Specifies the keepalive duration [default: 500]
```

*A small keepalive implies more refresh requests to the server but less
downtime due to a potential network failure. With a keepalive of 500, Himalaya
will refresh its connection every 5 mins. But it also means that if you loose
your network connection, you will have to wait 5 mins (or less) to get back
your notifier working.*

For example:

```sh
himalaya notify

# With a shorter keepalive duration
himalaya notify -k 60
```
