Himalaya is customizable via a TOML file (located at `~/.config/himalaya/config.toml`):

```toml
name          = "Full name"
downloads_dir = "/abs/path/to/downloads" # default: /tmp

[account-name]
default       = true                     # default: false
name          = "Full name"              # default: global name
downloads_dir = "/abs/path/to/downloads" # default: global downloads_dir
email         = "test@mail.com"

imap_host       = "imap.mail.com"
imap_port       = 993
imap_login      = "test@mail.com"
imap_passwd_cmd = "pass show account-1"

smtp_host       = "smtp.gmail.com"
smtp_port       = 487
smtp_login      = "test@mail.com"
smtp_passwd_cmd = "pass show account-1"
```