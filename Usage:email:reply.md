Replies to an email by opening the default editor (the one specified
in the `$EDITOR` environment variable). The email is in a raw format,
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
himalaya reply [FLAGS] [OPTIONS] <ID>

FLAGS:
    -e, --encrypt    Encrypts the email
    -h, --help       Prints help information
    -A, --all        Includes all recipients
    -V, --version    Prints version information

OPTIONS:
    -a, --attachment <PATH>...    Adds attachment to the email

ARGS:
    <ID>    Specifies the target email
```

### Examples

```console
$ himalaya reply 42

# Reply to all recipients
$ himalaya reply --all 42
```
