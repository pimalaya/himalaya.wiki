Himalaya takes its [TOML](https://toml.io/en/) configuration from one
of those paths:

* `$XDG_CONFIG_HOME/himalaya/config.toml`
* `$HOME/.config/himalaya/config.toml`
* `$HOME/.himalayarc`

The configuration file path can be overridden with the argument
`--config|-c`.

The file should follow this format:

```toml
global-config

[account-name-1]
account-config-1

[account-name-2]
account-config-2

…
```

## Global config

The global config is the config that will be applied by default to all
the accounts.

* `display-name`: Represents the full display name of the user. It is
  used for building the sender address `From` when composing
  emails. [string]

* `signature-delim`: Overrides the default signature delimiter
  `"--\n"`. [string]

* `signature`: Represents the signature to add at the bottom of all
  emails. It can be a string or a path to a signature file. The
  signature supports TOML
  [multiline](https://toml.io/en/). [string|path]

  ```toml
  signature = "~/.signature"
  
  signature = """
  Thank you,
  Regards,
  """
  ```

* `downloads-dir`: Represents the directory to use when downloading
  attachments. [path]

* `folder-listing-page-size`: Represents the default page size used
  for folder listings. [number]

* `folder-aliases`: Represents the folder aliases.

  ```toml
  [account-name.folder-aliases]
  folder-1 = "alias-1"
  folder-2 = "alias-2"
  ```

* `email-listing-page-size`: Represents the default page size used for
  email listings. [number]

* `email-reading-headers`: Represents the default headers shown when
  reading emails. [array[string]]

* `email-reading-format`: Represents the format type as described in
  the [RFC2646](https://www.ietf.org/rfc/rfc2646.txt). [struct]

  * `flowed`: Does not restrict the content width.
  
    ```toml
    [account-name.format]
    type = "flowed"
    ```
  
  * `fixed`: Forces the content width with a fixed amount of pixels.
  
    ```toml
    [account-name.format]
    type = "fixed"
    width = <number>
    ```
  
  * `auto`: Makes the content fit the terminal.
  
    ```toml
    [account-name.format]
    type = "auto"
    ```

* `email-writing-encrypt-cmd`: Represents the shell command used to
  encrypt emails. [string]

  The command should be a script that takes 2 parameters: the email of
  the recipient and the temporary path containing the message to
  encrypt. Example with [GPG](https://gnupg.org/): `gpg -o - -eqar`

* `email-reading-decrypt-cmd`: Represents the command used to decrypt
  emails. [string]

  The command should be a script that takes 1 parameter: the temporary
  path containing the message to decrypt. Example with
  [GPG](https://gnupg.org/): `gpg -dq`.

* `email-hooks`: Represents shell commands executed at specific email
  lifecycle. [struct]

  ```toml
  [account-name.email-hooks]
  pre-send = "process-markdown.sh"
  ```

* `notify-cmd`: Represents the shell command used to notify user when
  receiving a new message. The command should be an executable (or a
  script) that accepts two string parameters: the sender and the
  subject. [string]

* `notify-query`: Represents the IMAP query used by `notify-cmd` to
  check new messages (default = `"NEW"`). [string]

* `watch-cmds`: Represents the shell commands to execute when changes
  occur on the IMAP server. [array[string]]

## Account config

The account config inherits from the global config, plus:

* `email` (required): Represents the email of the account. [string]

* `backend` (required): Represents the [Backend config]. [struct]

* `sender` (required): Represents the [Sender config]. [path]

## Backend config

### backend = "imap"

* `imap-host` (required): Represents the server hostname. [string]

* `imap-port` (required): Represents the server port. [number]

* `imap-ssl`: Enables SSL. [boolean]

* `imap-starttls`: Enables STARTTLS. [boolean]

* `imap-insecure`: Allows invalid certificates, mostly for testing
  purpose. [boolean]

* `imap-login` (required): Represents the account login. [string]

* `imap-passwd-cmd` (required): Represents the shell command used to
  retrieved the account password. [string]

### backend = "maildir"

* `maildir-root-dir` (required): Represents the path to the root
  directory. [path]

*Note: with the Maildir backend, the `folder-aliases` option can
contain path to other Maildir folders. For example, if your inbox is
located at `/my/maildir` and your sent folder at `/my/maildir/sent`,
then you can set up this kind of alias:*

```toml
backend = "maildir"
maildir-root-dir = "/my/maildir"
[my-account.folder-aliases]
inbox = "/my/maildir"
sent = "/my/maildir/sent"
```
  
### backend = "notmuch"

To activate this backend, you need to:

1. Compile himalaya from sources with the notmuch feature enabled:
  `cargo install --features notmuch himalaya`.
  
2. Have the [`libnotmuch`](https://notmuchmail.org/#index7h2)
  available on your system.

* `notmuch-db-path` (required): Represents the path to the notmuch
  database file. [path]

*Note: since there is no concept of mailbox in Notmuch, the
`folder-aliases` option can be used to define custom Notmuch
queries. For example, you could define a virtual mailbox that list all
messages with both tags `inbox` and `work`:*

```toml
backend = "notmuch"
notmuch-db-path = "/my/notmuch"
[my-account.folder-aliases]
work = "tag:inbox and tag:work"
```

## Sender config

### sender = "smtp"

* `smtp-host` (required): Represents the SMTP server
  hostname. [string]

* `smtp-port` (required): Represents the SMTP server port. [number]

* `smtp-ssl`: Enables SSL. [boolean]

* `smtp-starttls`: Enables STARTTLS. [boolean]

* `smtp-insecure`: Trusts any certificate. [boolean]

* `smtp-login` (required): Represents the SMTP login. [string]

* `smtp-passwd-cmd` (required): Represents the SMTP password shell
  command used to retrieved the account password. [string]

  *Warning: if you use `echo` to display your password, do not forget
  to escape it. Special chars may be interpreted wrongly by the
  shell. See [#189](https://github.com/soywod/himalaya/issues/189).*

### sender = "sendmail"

* `sendmail-cmd` (required): Represents the shell command used to send
  emails. [string]

## Full example

```toml
display-name = "Paul DURANT"
downloads-dir = "~/Downloads"
signature = "Cordialement,\nPaul DURANT"
email-listing-page-size = 50

[gmail]
default = true
email = "p.durant@gmail.com"

backend = "imap"
imap-host = "imap.gmail.com"
imap-port = 993
imap-login = "p.durant@gmail.com"
imap-passwd-cmd = "pass show gmail"

sender = "smtp"
smtp-host = "smtp.gmail.com"
smtp-port = 465
smtp-login = "p.durant@gmail.com"
smtp-passwd-cmd = "pass show gmail"

[gmail.folder-aliases]
sent = "[Gmail]/Sent Mail"
drafts = "[Gmail]/Drafts"

[outlook]
email = "pdurant@outlook.com"
email-listing-page-size = 25
signature = """
Regards,
Paul DURANT
Sent from Outlook
"""

sender = "sendmail"
sendmail-cmd = "/usr/bin/msmtp"

backend = "imap"
imap-host = "outlook.office365.com"
imap-port = 993
imap-login = "pdurant@outlook.com"
imap-passwd-cmd = "security find-internet-password -gs outlook -w"

[posteo-local]
email = "paul.durant@localhost"
display-name = "Paul D."
downloads-dir = "~/Downloads/posteo"

backend = "maildir"
maildir-root-dir = "~/Maildir"

sender = "smtp"
smtp-host = "posteo.de"
smtp-port = 465
smtp-login = "paul.durant@posteo.com"
smtp-passwd-cmd = "security find-internet-password -gs posteo -w"

[posteo-local.mailboxes]
sent = "Sent" # points to ~/Maildir/.Sent
drafts = "~/Maildir/custom/drafts"
```
