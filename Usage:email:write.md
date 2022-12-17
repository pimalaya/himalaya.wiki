Writes a new email by opening the default editor (the one specified in
the `$EDITOR` environment variable). The email is in a raw format,
which means headers are at the top and body at the bottom. The headers
and the body **NEED** to be separated by a new line, otherwise errors
like `Unexpected newline in header key` will occur. See the
[RFC822](https://tools.ietf.org/html/rfc822) for more information.

Once the editor exited, the following actions will be prompted:

```
(s)end, (e)dit, (l)ocal/(r)emote draft or (d)iscard?
```

- `s` sends the draft
- `e` reopens your editor
- `l` saves the draft locally
- `r` saves the draft remotely (in the draft folder)
- `d` discards the draft

## Usage

```
himalaya write [FLAGS] [OPTIONS]

FLAGS:
    -e, --encrypt    Encrypts the email
        --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -a, --attachment <PATH>...    Adds attachment to the email
    -b, --bcc <ADDR>...           Overrides the Bcc header
    -B, --body <STRING>           Overrides the body
    -c, --cc <ADDR>...            Overrides the Cc header
    -f, --from <ADDR>...          Overrides the From header
    -h, --header <KEY:VAL>...     Overrides a specific header
    -S, --signature <STRING>      Overrides the signature
    -s, --subject <STRING>        Overrides the Subject header
    -t, --to <ADDR>...            Overrides the To header
```

### Examples

```console
$ himalaya write

# With attachments
$ himalaya write -a /tmp/document.pdf -a /tmp/screenshot.png
```
