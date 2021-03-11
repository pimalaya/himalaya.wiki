Himalaya is customizable via a [TOML](https://toml.io/en/) file. The file can be located at:

* `$XDG_CONFIG_HOME/himalaya/config.toml`
* `$HOME/.config/himalaya/config.toml`
* `/tmp/himalaya/config.toml`

The file should follow this format:

```
{
  name: string
  downloads-dir: optional<string> (default to `/tmp`)

  [account_name: string]: {
    name: optional<string> (default to global `name`)
    downloads-dir: optional<string> (default to global `downloads-dir`)
    default: optional<boolean> (default to `false`)
    email: string

    imap-host: string
    imap-port: integer
    imap-login: string
    imap-passwd-cmd: string

    smtp-host: string
    smtp-port: integer
    smtp-login: string
    smtp-passwd-cmd: string
  }
}
```

## Global properties

* `name`: full name of the user
* `downloads-dir`: folder used to download attachments

## Account properties

Himalaya supports the multi accounts. Each accounts should be included in a TOML section with a unique name.

* `name`: override the global `name` for this account
* `downloads-dir`: override the global `downloads-dir` for this account
* `default`: should use this account by default (if no account specified when using the CLI)
* `email`: account's email address
* `(imap|smtp)-host`: server hostname
* `(imap|smtp)-port`: server port
* `(imap|smtp)-login`: account login
* `(imap|smtp)-passwd-cmd`: shell command used to retrieved the account password. Eg:
  * Using [pass](https://www.passwordstore.org/): `pass show my-password`
  * Using macOS's security tool: `security find-internet-password -gs my-password -w`


## Example

```toml
name = "Paul DURANT"
downloads-dir = "/home/pdurant/Downloads"

[gmail]
default = true
email = "p.durant@gmail.test.com"

imap-host = "imap.gmail.com"
imap-port = 993
imap-login = "p.durant@gmail.test.com"
imap-passwd-cmd = "pass show gmail"

smtp-host = "smtp.gmail.com"
smtp-port = 487
smtp-login = "p.durant@gmail.test.com"
smtp-passwd-cmd = "pass show gmail"

[posteo]
name = "Paul D."
downloads-dir = "/home/pdurant/Downloads/posteo"
email = "paul.durant@posteo.test"

imap-host = "posteo.de"
imap-port = 993
imap-login = "paul.durant@posteo.test.com"
imap-passwd-cmd = "pass show posteo"

smtp-host = "posteo.de"
smtp-port = 487
smtp-login = "paul.durant@posteo.test.com"
smtp-passwd-cmd = "pass show posteo"
```
