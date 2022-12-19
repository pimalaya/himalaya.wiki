Himalaya can receive real-time notifications with the commands `watch`
and `notify` using the [IMAP IDLE
mode](https://en.wikipedia.org/wiki/IMAP_IDLE)

*Note: this feature is only available for the `imap` backend.*

## Watch

When a change occurs on the IMAP server, it executes all the
`watch-cmds` defined in your [config](./Configuration). This is useful
for example to synchronize locally your emails with external tools. To
receive notifications when a new email arrives, see the
[`notify`](Notify options) command.

You can integrate `watch` in any kind of service. For example, with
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

```shell
systemctl --user enable himalaya.service
systemctl --user start  himalaya.service
```

### Options

#### `-k|--keepalive`

Represents the time (in seconds) the IDLE session stays alive till it
get reset.

```shell
$ himalaya notify -k 60
```

*Note: A small keepalive implies more refresh requests to the server
but less downtime due to a potential network failure. With a keepalive
of 500, Himalaya will refresh its connection every 5 mins. But it also
means that if you loose your network connection, you will have to wait
5 mins (or less) to get back your notifier working.*

## Notify

When a new email arrives, it executes the command `notify-cmd` defined
in your [configuration](./Configuration). By default, it will execute
the command:

```shell
notify-send "📫 <sender>" "<subject>"
```

Available placeholders:

* `<sender>`: represents the first sender of the new email
* `<subject>`: represents the subject of the new email
* `<id>`: represents the new email identifier

You can integrate this command in any kind of service. For example,
with [`systemd`](https://en.wikipedia.org/wiki/Systemd):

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

```shell
systemctl --user enable himalaya.service
systemctl --user start  himalaya.service
```

### Options

The `notify` command takes the same options as the `watch` command.
