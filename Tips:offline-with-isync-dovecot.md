**NOTE**: since the introduction of the [maildir backend](https://github.com/soywod/himalaya/issues/43) (or alternatively `notmuch`), there is a much easier way to enable offline usage of `himalaya`. Check out their respective sections in the [configuration wiki page](https://github.com/soywod/himalaya/wiki/Configuration:config-file).

For this configuration, I will use my personal information (do not forget to
change them):

- full name: `Clément DOUIN`
- unix user name: `soywod`
- email address: `clement.douin@posteo.net`

## isync

[isync](https://isync.sourceforge.io/) is a CLI mailbox synchronizer.

In our example, we will configure the tool to synchronize our remote IMAP emails
with a local [Maildir](https://en.wikipedia.org/wiki/Maildir) folder:

```cfg
# Configure the "posteo" account
IMAPAccount posteo
Host posteo.de
User clement.douin@posteo.net
PassCmd "pass show posteo"
SSLType IMAPS

# Define the remote branch of our account (IMAP)
IMAPStore posteo-remote
Account posteo

# Define the local branch of our account (Maildir)
MaildirStore posteo-local
SubFolders Verbatim
Path ~/.local/share/mail/clement.douin@posteo.net/
Inbox ~/.local/share/mail/clement.douin@posteo.net/INBOX

# Configure the isync channel
Channel personal-posteo
Far :posteo-remote:
Near :posteo-local:
Patterns *
SyncState *
Create Both
```

We can start the synchronization with:

```console
mbsync posteo
```

*The initial synchronization may take a while to execute.*

## Dovecot

To read our local `Maildir` folder, we will use
[Dovecot](https://www.dovecot.org/).

### Maildir

Let's define the `Maildir` folder:

```cfg
# /etc/dovecot/conf.d/10-mail.conf

mail_location = maildir:%h/.local/share/mail/%u:INBOX=%h/.local/share/mail/%u/INBOX:LAYOUT=fs

namespace inbox {
  inbox = yes
}
```

`%h` is the home path of the user and `%u` the account name (in our case it is
the email address).

Now we can subscribe to usual folders:

```cfg
# /etc/dovecot/conf.d/15-mailboxes.conf

namespace inbox {
  mailbox Drafts {
    auto = subscribe
    special_use = \Drafts
  }
  mailbox Sent {
    auto = subscribe
    special_use = \Sent
  }
  mailbox Archives {
    auto = subscribe
    special_use = \Archive
  }
  mailbox Trash {
    auto = subscribe
    special_use = \Trash
  }
  mailbox Junk {
    auto = subscribe
    special_use = \Junk
  }
}
```

### Authentication

First we need to generate a password for our virtual user:

```console
doveadm pw -s CRYPT
```

This generates something like:

```
{CRYPT}$2y$05$AgvlJKRxgpYfNumFuaOnjOUHfU5DtaDeHK/77Tk16Pngk06phoBPu
```

Then we can add our user to the dovecot's users database (it follows the
`/etc/passwd` format, see
https://doc.dovecot.org/configuration_manual/authentication/passwd_file/):

```cfg
# /etc/dovecot/users

clement.douin@posteo.net:{CRYPT}$2y$05$AgvlJKRxgpYfNumFuaOnjOUHfU5DtaDeHK/77Tk16Pngk06phoBPu:soywod:soywod::/home/soywod::
```

Now we can ask dovecot to use this database:

```cfg
# /etc/dovecot/conf.d/auth-passwdfile.conf.ext

passdb {
  driver = passwd-file
  args = username_format=%u /etc/dovecot/users
}

userdb {
  driver = passwd-file
  args = username_format=%u /etc/dovecot/users
}
```

```cfg
# /etc/dovecot/conf.d/10-auth.conf

auth_mechanisms = plain

!include auth-passwdfile.conf.ext
```

### SSL

Since we are using dovecot as a proxy for our `Maildir`, we can generate
self-signed certs. Dovecot provides a `mkcert.sh` (on Arch Linux it is available
at `/usr/share/doc/dovecot`) that creates certs for us:

```console
sudo chmod +x /usr/share/doc/dovecot/mkcert.sh
sudo /usr/share/doc/dovecot/mkcert.sh
```

### Service

Now everything is configured, we can restart and enable dovecot:

```console
sudo systemctl restart dovecot
sudo systemctl enable dovecot
```

The IMAP server should be available at `localhost:993`. You can check with:

```console
telnet localhost 993
```

## Himalaya

We need to create 2 different Himalaya accounts:

- One that points to our local IMAP server
- One that points to the remote server (to receive notifications in idle mode)

```toml
# ~/.config/himalaya/config.toml

name = "Clément DOUIN"
downloads-dir = "/home/soywod/Downloads"
watch-cmds = ["mbsync posteo"]

[posteo]
default = true
email = "clement.douin@posteo.net"

imap-host = "localhost"
imap-port = 993
imap-insecure = true # This is necessary for our self-signed cert
imap-login = "clement.douin@posteo.net"
imap-passwd-cmd = "pass show posteo"

smtp-host = "posteo.de"
smtp-port = 465
smtp-login = "clement.douin@posteo.net"
smtp-passwd-cmd = "pass show posteo"

[posteo-idle]
email = "clement.douin@posteo.net"

imap-host = "posteo.de"
imap-port = 993
imap-login = "clement.douin@posteo.net"
imap-passwd-cmd = "pass show posteo"

smtp-host = "posteo.de"
smtp-port = 465
smtp-login = "clement.douin@posteo.net"
smtp-passwd-cmd = "pass show posteo"
```

The last step is to update our [idle service](./Usage:msg:idle) (to make it
point to the `posteo-idle` account instead):

```ini
# ~/.config/systemd/user/himalaya.service

[Unit]
Description=Himalaya new emails notifier

[Service]
ExecStart=himalaya --account posteo-idle idle
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```console
systemctl --user restart himalaya
```

Now, our configuration is ready. Whenever the service receives a notification
from the IMAP server, the local `Maildir` is updated!
