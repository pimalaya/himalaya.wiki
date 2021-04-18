Sends a raw message to the specified mailbox.

## Usage

```
himalaya send [-- <message>...]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <message>...
```

For example:

```sh
himalaya send -- From: test@mail.com\r\n\r\nHello

# Save to the specified mailbox
himalaya send -- From: test@mail.com\r\n\r\nHello
```
