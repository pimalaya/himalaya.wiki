Himalaya takes its [TOML](https://toml.io/en/) configuration from one
of those paths:

* `$XDG_CONFIG_HOME/himalaya/config.toml`
* `$HOME/.config/himalaya/config.toml`
* `$HOME/.himalayarc`

The configuration path can be overridden with the argument
`--config|-c`.

The file should follow this format:

```
global-config

[account-name-1]
account-config
backend-config

[account-name-2]
account-config
backend-config

…
```

## Global config

`name` (REQUIRED): Represents the full display name of the user. It is used for building the sender address when composing messages. [string]

`downloads-dir`: Represents the directory to use when downloading attachments. [path]

`signature`: Represents the signature to add at the bottom of all messages. It can be a string or a path to a signature file. The signature supports TOML [multiline](https://toml.io/en/). [string|path]

```toml
signature = """
Thank you,
Regards,
"""
```

`signature-delimiter`: Overrides the default signature delimiter `"-- \n"`. [string]

`default-page-size`: Represents the default page size used for listings. [number]

`notify-cmd`: Represents the shell command used to notify user when receiving a new message. The command should be an executable (or a script) that accepts two string parameters: the sender and the subject. [string]

`notify-query`: Represents the IMAP query used by `notify-cmd` to check new messages (default = `"NEW"`). [string]

`watch-cmds`: Represents the shell commands to execute when changes occur on the IMAP server. [array(string)]

## Account config

`name`: Overrides the global `name`. [string]

`downloads-dir`: Overrides the global `downloads-dir`. [path]

`signature`: Overrides the global `signature`. [path|string]

`signature-delimiter`: Overrides the global `signature-delimiter`. [string]

`default-page-size`: Overrides the global `default-page-size`. [number]

`notify-query`: Overrides the global `notify-query`. [string]

`watch-cmds`: Overrides the global `watch-cmds`. [array(string)]

`format`: Represents the format type as described in the [RFC2646](https://www.ietf.org/rfc/rfc2646.txt). [struct]

* `flowed`: Does not restrict the content width.

```toml
[account-name]
format = { type = "flowed" }

# or

[account-name.format]
type = "flowed"
```

* `fixed`: Forces the content width with a fixed amount of pixels.

```toml
[account-name]
format = { type = "fixed", width = <number> }

# or

[account-name.format]
type = "fixed"
width = <number>
```

* `auto`: Makes the content fit the terminal.

```toml
[account-name]
format = { type = "auto" }

# or

[account-name.format]
type = "auto"
```

`read-headers`: Represents the default headers displayed at the top of the message when using the `read` command. [array(string)]

`mailboxes`: Represents the mailbox aliases. [struct]

There are 3 main aliases you can define: `inbox`, `sent` and
`draft`. You can also add custom aliases.

`default`: Represents the default value of the account. Setting it to `true` will make this account the default one if none given. [boolean]

`email` (REQUIRED): Represents the full email address of the user account. [string]

`smtp-host` (REQUIRED): Represents the SMTP server hostname. [string]

`smtp-port` (REQUIRED): Represents the SMTP server port. [number]

`smtp-starttls`: Enables StartTLS. [boolean]

`smtp-insecure`: Trusts any certificate. [boolean]

`smtp-login` (REQUIRED): Represents the SMTP login. [string]

`smtp-passwd-cmd` (REQUIRED): Represents the SMTP password shell command used to retrieved the account password. [string]

*Warning: if you use `echo` to display your password, do not forget to escape it. Special chars may be interpreted wrongly by the shell. See
[#189](https://github.com/soywod/himalaya/issues/189).*

`pgp-encrypt-cmd` *(experimental)*: Represents the shell command used to encrypt a message. [string]

The command should be a script that takes 2 parameters: the email of the recipient and the temporary path containing the message to encrypt. Example with [GPG](https://gnupg.org/): `gpg -o - -eqar`

`pgp-decrypt-cmd` *(experimental)*: Represents the command used to decrypt a message. [string]

The command should be a script that takes 1 parameter: the temporary path containing the message to decrypt. Example with [GPG](https://gnupg.org/): `gpg -dq`.

## Backend config

The backend attached to an account can be chosen by specifying one of this backend config:

### IMAP

* `imap-host` (REQUIRED): server hostname [string]
* `imap-port` (REQUIRED): server port [number]
* `imap-starttls`: use STARTTLS instead of TLS/SSL [boolean]
* `imap-insecure`: allow invalid certificates (for testing purpose) [boolean]
* `imap-login` (REQUIRED): account login [string]
* `imap-passwd-cmd` (REQUIRED): shell command used to retrieved the account password [string]

### Maildir *(experimental)*

* `maildir-dir` (REQUIRED): path to the root directory [path]

*Note: with the Maildir backend, the `mailboxes` option can contain path to other Maildir folders. For example, if your inbox is located at `/my/maildir` and your sent folder at `/my/maildir/sent`, then you can set up this kind of alias:*

```toml
maildir-dir = "/my/maildir"
[my-account.mailboxes]
inbox = "/my/maildir"
sent = "/my/maildir/sent"
```

### Notmuch *(experimental)*

To activate this backend, you need to:

- Compile himalaya from sources with the notmuch feature enabled: `cargo install --features notmuch himalaya`
- Have the [`libnotmuch`](https://notmuchmail.org/#index7h2) available on your system

* `notmuch-database-dir` (REQUIRED): path to the database directory [path]

*Note: since there is no concept of mailbox in Notmuch, the `mailboxes` option can be used to define custom Notmuch queries. For example, you could define a virtual mailbox that list all messages with both tags `inbox` and `work`:*

```toml
notmuch-database-dir = "/my/notmuch"
[my-account.mailboxes]
work = "tag:inbox and tag:work"
```

## Example

```toml
name = "Paul DURANT"
downloads-dir = "~/Downloads"
signature = "Cordialement,\nPaul DURANT"
default-page-size = 50
watch-cmds = ["mbsync -a"]

[gmail]
default = true
email = "p.durant@gmail.com"

smtp-host = "smtp.gmail.com"
smtp-port = 465
smtp-login = "p.durant@gmail.com"
smtp-passwd-cmd = "pass show gmail"

imap-host = "imap.gmail.com"
imap-port = 993
imap-login = "p.durant@gmail.com"
imap-passwd-cmd = "pass show gmail"

[gmail.mailboxes]
sent = "[Gmail]/Sent Mail"
draft = "[Gmail]/Drafts"

[outlook]
email = "pdurant@outlook.com"
default-page-size = 25
signature = """
Regards,
Paul DURANT
Sent from Outlook
"""

smtp-host = "smtp.office365.com"
smtp-port = 587
smtp-starttls = true
smtp-login = "pdurant@outlook.com"
smtp-passwd-cmd = "security find-internet-password -gs outlook -w"

imap-host = "outlook.office365.com"
imap-port = 993
imap-login = "pdurant@outlook.com"
imap-passwd-cmd = "security find-internet-password -gs outlook -w"

[posteo-local]
name = "Paul D."
downloads-dir = "~/Downloads/posteo"
email = "paul.durant@localhost"

smtp-host = "posteo.de"
smtp-port = 465
smtp-login = "paul.durant@posteo.com"
smtp-passwd-cmd = "security find-internet-password -gs posteo -w"

maildir-dir = "~/Maildir"

[posteo-local.mailboxes]
sent = "Sent" # will point to ~/Maildir/.Sent
draft = "~/Maildir/custom/drafts"
```
