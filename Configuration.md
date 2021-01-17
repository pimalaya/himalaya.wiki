Himalaya is customizable via a [TOML](https://toml.io/en/) file. The file can be located at:

* `$XDG_CONFIG_HOME/himalaya/config.toml`
* `$HOME/.config/himalaya/config.toml`
* `/tmp/himalaya/config.toml`

The file should follow this format:

```
{
  name: string
  downloads_dir: optional<string> (default to `/tmp`)

  [account_name: string]: {
    name: optional<string> (default to global `name`)
    downloads_dir: optional<string> (default to global `downloads_dir`)
    default: optional<boolean> (default to `false`)
    email: string

    imap_host: string
    imap_port: integer
    imap_login: string
    imap_passwd_cmd: string

    smtp_host: string
    smtp_port: integer
    smtp_login: string
    smtp_passwd_cmd: string
  }
}
```

## Global properties

* `name`: full name of the user
* `downloads_dir`: folder used to download attachments

## Account properties

Himalaya supports the multi accounts. Each accounts should be included in a TOML section with a unique name.

* `name`: override the global `name` for this account
* `downloads_dir`: override the global `downloads_dir` for this account
* `default`: should use this account by default (if no account specified when using the CLI)
* `email`: account's email address
* `(imap|smtp)_host`: server hostname
* `(imap|smtp)_port`: server port
* `(imap|smtp)_login`: account login
* `(imap|smtp)_passwd_cmd`: shell command used to retrieved the account password. Eg:
  * Using [pass](https://www.passwordstore.org/): `pass show my-password`
  * Using macOS's security tool: `security find-internet-password -gs my-password -w`


## Example

```toml
name = "Paul DURANT"
downloads_dir = "/home/pdurant/Downloads"

[gmail]
default = true
email = "p.durant@gmail.test.com"

imap_host = "imap.gmail.com"
imap_port = 993
imap_login = "p.durant@gmail.test.com"
imap_passwd_cmd = "pass show gmail"

smtp_host = "smtp.gmail.com"
smtp_port = 487
smtp_login = "p.durant@gmail.test.com"
smtp_passwd_cmd = "pass show gmail"

[posteo]
name = "Paul D."
downloads_dir = "/home/pdurant/Downloads/posteo"
email = "paul.durant@posteo.test"

imap_host = "posteo.de"
imap_port = 993
imap_login = "paul.durant@posteo.test.com"
imap_passwd_cmd = "pass show posteo"

smtp_host = "posteo.de"
smtp_port = 487
smtp_login = "paul.durant@posteo.test.com"
smtp_passwd_cmd = "pass show posteo"
```