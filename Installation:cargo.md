Himalaya can be installed with
[cargo](https://doc.rust-lang.org/cargo/):

```console
cargo install himalaya
```

You can also use the git repository for a more up-to-date (but less
stable) version:

```console
cargo install --branch develop --git https://github.com/soywod/himalaya himalaya
```

Himalaya comes with 3 default features:

* `imap-backend` which activates the IMAP backend
* `maildir-backend` which activates the Maildir backend

There is also optional features:

* `notmuch-backend` which activates the Notmuch backend

By choosing features you need, you can build a smaller executable. For
example, if you only need the `maildir-backend`, you can run this
command:

```console
cargo install --no-default-features --features maildir-backend himalaya
```
