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

# Using stdin
himalaya send < my-template.mail
cat my-template.mail | himalaya send
```
