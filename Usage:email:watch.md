Starts a session in idle mode (blocking). When a change occurs on the server,
it runs all the commands defined in
[`watch-cmds`](./Configuration:config-file).

You can integrate this command in any kind of service. For example, with
[`systemd`](https://en.wikipedia.org/wiki/Systemd):

```ini
# ~/.config/systemd/user/himalaya.service

[Unit]
Description=Himalaya watcher
After=network.target

[Service]
ExecStart=himalaya watch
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
himalaya watch [OPTIONS]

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
himalaya watch

# With a shorter keepalive duration
himalaya watch
```
