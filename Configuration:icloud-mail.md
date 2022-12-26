From the [iCloud Mail](https://support.apple.com/en-us/HT202304)
support page:

* The IMAP connection should be established using SSL on the port
  `993`.
* the IMAP login should be the name of your iCloud Mail email address
  (for example, `johnappleseed`, not `johnappleseed@icloud.com`)
* the SMTP connection should be established using STARTTLS on the port
  `587`.
* the SMTP login should be your full iCloud Mail email address (for
  example, `johnappleseed@icloud.com`, not `johnappleseed`)

## Example

```toml
display-name = "John APPLESEED"

[outlook]
email = "johnappleseed@icloud.com"
signature = """
Regards,
John AppleSeed
Sent from iCloud
"""

backend = "imap"
imap-host = "imap.mail.me.com"
imap-port = 993
imap-login = "johnappleseed"
imap-passwd-cmd = "security find-internet-password -gs icloud -w"

sender = "smtp"
smtp-host = "smtp.mail.me.com"
smtp-port = 587
smtp-starttls = true
smtp-login = "johnappleseed@icloud.com"
smtp-passwd-cmd = "security find-internet-password -gs icloud -w"
```
