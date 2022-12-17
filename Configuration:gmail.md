Gmail users need to create a third party app and generate a password
that they can authenticate with. Indeed, Google passwords cannot be
used directly.

![image](https://user-images.githubusercontent.com/10437171/113521853-71b42400-959c-11eb-9990-2b6e11bddf0e.png)

*Note: if you don't see this panel, try to activate the 2-step
verification.*

## Example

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
```

## Links

* https://support.google.com/accounts/answer/3466521?hl=en
* https://support.google.com/accounts/answer/185833?hl=en
* https://github.com/soywod/himalaya/issues/52
