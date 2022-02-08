Himalaya takes its [TOML](https://toml.io/en/) configuration from one of those
paths:

* `$XDG_CONFIG_HOME/himalaya/config.toml`
* `$HOME/.config/himalaya/config.toml`
* `$HOME/.himalayarc`

The configuration path can be forced with the argument `--config|-c`.

The file should follow this format:

```
global-settings

[account-name-1]:
account-specific-settings

[account-name-2]:
account-specific-settings

…
```

## Global settings

* `name`: full display name of the user [string]
* `downloads-dir`: directory to use when downloading attachments [string]
* `signature-delimiter`: override the default signature delimiter "-- \n" [string]
* `signature`: signature to add at the bottom of all messages [string]
* `default-page-size`: default page size used for listing (0 = no pagination = all results) [number]
* `inbox-folder`: overrides the default "INBOX" folder name [string]
* `sent-folder`: overrides the default "Sent" folder name [string]
* `draft-folder`: overrides the default "Drafts" folder name [string]
* `notify-cmd`: shell command used to notify user when receiving a new message [string]
* `notify-query`: IMAP query used by `notify-cmd` to check new messages (default = `"NEW"`) [string]
* `watch-cmds`: shell commands to execute when changes occur on the server [array]

*Note: the `notify-cmd` accepts two string parameters: the sender and the subject.*

*Note: the `signature` supports [multiline](https://toml.io/en/):*

```toml
signature = """
Thank you,
Regards,
"""
```

## Account-specific settings

* `name`: overrides the global `name` [string]
* `downloads-dir`: overrides the global `downloads-dir` [string]
* `signature-delimiter`: overrides the global `signature-delimiter` [string]
* `signature`: overrides the global `signature` [string]
* `default-page-size`: overrides the global `default-page-size` [number]
* `inbox-folder`: overrides the global `inbox-folder` [string]
* `send-folder`: overrides the global `send-folder` [string]
* `draft-folder`: overrides the global `draft-folder` [string]
* `notify-query`: overrides the global `notify-query` [string]
* `watch-cmds`: overrides the global `watch-cmds` [array]
* `default`: should take this account by default [boolean]
* `email`: account's email address [string]
* `(imap|smtp)-host`: server hostname [string]
* `(imap|smtp)-port`: server port [number]
* `(imap|smtp)-starttls`: use STARTTLS instead of TLS/SSL [boolean]
* `(imap|smtp)-insecure`: allow invalid certificates (for testing purpose) [boolean]
* `(imap|smtp)-login`: account login [string]
* `(imap|smtp)-passwd-cmd`: shell command used to retrieved the account password [string]
* `pgp-encrypt-cmd`: shell command used to encrypt messages [string]<br>
*Experimental*: the command should be a script that takes 2 parameters: the email of the recipient and the temporary path containing the message to encrypt. Example with [GPG](https://gnupg.org/): `gpg -o - -eqar`
* `pgp-decrypt-cmd`: shell command used to decrypt messages [string]<br>
*Experimental*: the command should be a script that takes 1 parameter: the temporary path containing the message to decrypt. Example with [GPG](https://gnupg.org/): `gpg -dq`.

*Warning: if you use `echo` to display your password with `imap-passwd-cmd` or `smtp-passwd-cmd`, do not forget to escape it. Special chars may be interpreted wrongly by the shell. See [#189](https://github.com/soywod/himalaya/issues/189).*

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

imap-host = "imap.gmail.com"
imap-port = 993
imap-login = "p.durant@gmail.com"
imap-passwd-cmd = "pass show gmail"

smtp-host = "smtp.gmail.com"
smtp-port = 465
smtp-login = "p.durant@gmail.com"
smtp-passwd-cmd = "pass show gmail"

[outlook]
default-page-size = 25
signature = """
Regards,
Paul DURANT
Sent from Outlook
"""

imap-host = "outlook.office365.com"
imap-port = 993
imap-login = "pdurant@outlook.com"
imap-passwd-cmd = "echo -n password"

smtp-host = "smtp.office365.com"
smtp-port = 587
smtp-starttls = true
smtp-login = "pdurant@outlook.com"
smtp-passwd-cmd = "echo password"

[posteo]
name = "Paul D."
downloads-dir = "~/Downloads/posteo"
email = "paul.durant@posteo.test"

imap-host = "posteo.de"
imap-port = 993
imap-login = "paul.durant@posteo.com"
imap-passwd-cmd = "security find-internet-password -gs posteo -w"

smtp-host = "posteo.de"
smtp-port = 465
smtp-login = "paul.durant@posteo.com"
smtp-passwd-cmd = "security find-internet-password -gs posteo -w"
```
