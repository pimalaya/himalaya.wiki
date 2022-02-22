Saves a raw message to the specified mailbox.

## Usage

```
himalaya save [-- <message>...]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <message>...    
```

For example:

```sh
himalaya save -- From: test@mail.com\r\n\r\nHello

# Save to the specified mailbox
himalaya --mailbox Sent save -- From: test@mail.com\r\n\r\nHello
```
