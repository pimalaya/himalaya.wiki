## File

Himalaya is customizable via a [TOML](https://toml.io/en/) file that should be
located at:

* `$XDG_CONFIG_HOME/himalaya/config.toml`
* `$HOME/.config/himalaya/config.toml`
* `$HOME/.himalayarc`

It can be overridden by the argument `--config|-c`.

The file should follow this format:

```
name: string
downloads-dir: optional<string> (default: `/tmp`)
notify-cmd: optional<string> (default: `notify-send`)
default-page-size: optional<number> (default: 10)
signature: optional<string>

[account 1]:
name: optional<string> (default: global `name`)
downloads-dir: optional<string> (default: global `downloads-dir`)
default-page-size: optional<number> (default: global `default-page-size`)
signature: optional<string> (default: global `signature`)
default: optional<boolean> (default: `false`)

imap-host: string
imap-port: integer
imap-starttls: optional<boolean> (default to `false`)
imap-insecure: optional<boolean> (default to `false`)
imap-login: string
imap-passwd-cmd: string

smtp-host: string
smtp-port: integer
smtp-starttls: optional<boolean> (default to `false`)
smtp-insecure: optional<boolean> (default to `false`)
smtp-login: string
smtp-passwd-cmd: string

[account 2]:
...
```

## Global settings

* `name`: full name of the user
* `downloads-dir`: folder used to download attachments
* `default-page-size`: default page size used for listing (0 = no pagination = all results in one page)
* `signature`: signature to add at the bottom of all messages
* `notify-cmd`: command used to notify user when receiving a new message
  * The command should accept two string parameters: the sender and the subject

## Account settings

Himalaya supports multi accounting. Each accounts should be included in a TOML
section with a unique name.

* `name`: override the global `name` for this account
* `downloads-dir`: override the global `downloads-dir` for this account
* `default-page-size`: override the global `default-page-size` for this account
* `signature`: override the global `signature` for this account
* `default`: should use this account by default (if no account specified while using the CLI)
* `email`: account's email address
* `(imap|smtp)-host`: server hostname
* `(imap|smtp)-port`: server port
* `(imap|smtp)-starttls`: use STARTTLS instead of TLS/SSL
* `(imap|smtp)-insecure`: allow invalid certificates, use with caution !
* `(imap|smtp)-login`: account login
* `(imap|smtp)-passwd-cmd`: shell command used to retrieved the account password. For eg:
  * Using [pass](https://www.passwordstore.org/): `pass show my-password`
  * Using macOS's security tool: `security find-internet-password -gs my-password -w`

## Example

```toml
name = "Paul DURANT"
downloads-dir = "/home/pdurant/Downloads"
default-page-size = 50
signature = "Cordialement,\nPaul DURANT"

[gmail]
default = true
email = "p.durant@gmail.com"

imap-host = "imap.gmail.com"
imap-port = 993
imap-login = "p.durant@gmail.com"
imap-passwd-cmd = "pass show gmail"

smtp-host = "smtp.gmail.com"
smtp-port = 487
smtp-login = "p.durant@gmail.com"
smtp-passwd-cmd = "pass show gmail"

[outlook]
default-page-size = 25
signature = "Regards,\nPaul DURANT\nSent from Outlook"

imap-host = "outlook.office365.com"
imap-port = 993
imap-login = "pdurant@outlook.com"
imap-passwd-cmd = "echo password"

smtp-host = "smtp.office365.com"
smtp-port = 587
smtp-starttls = true
smtp-login = "pdurant@outlook.com"
smtp-passwd-cmd = "echo password"

[posteo]
name = "Paul D."
downloads-dir = "/home/pdurant/Downloads/posteo"
email = "paul.durant@posteo.test"

imap-host = "posteo.de"
imap-port = 993
imap-login = "paul.durant@posteo.com"
imap-passwd-cmd = "security find-internet-password -gs posteo -w"

smtp-host = "posteo.de"
smtp-port = 487
smtp-login = "paul.durant@posteo.com"
smtp-passwd-cmd = "security find-internet-password -gs posteo -w"
```
