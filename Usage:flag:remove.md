Remove flags from a message.

## Usage

```
himalaya flags remove <UID> <FLAGS…>...

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <UID>          Specifies the targetted message
    <FLAGS…>...    IMAP flags (see https://tools.ietf.org/html/rfc3501#page-11)
```

For example:

```sh
himalaya flag remove 42 Seen Recent
```
