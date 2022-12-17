## Example

```toml
display-name = "Paul DURANT"
downloads-dir = "~/Downloads"

[outlook]
email = "p.durant@outlook.com"
email-listing-page-size = 25
signature-delim = "~~\n"
signature = """
Regards,
Paul DURANT
Sent from Outlook
"""

backend = "imap"
imap-host = "outlook.office365.com"
imap-port = 993
imap-login = "p.durant@outlook.com"
imap-passwd-cmd = "security find-internet-password -gs outlook -w"

sender = "smtp"
smtp-host = "smtp-mail.outlook.com"
smtp-port = 587
smtp-starttls = true
smtp-login = "p.durant@outlook.com"
smtp-passwd-cmd = "security find-internet-password -gs outlook -w"
```
