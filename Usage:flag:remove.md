Remove flags from a message.

## Usage

```
himalaya flag remove <SEQ> <FLAGS…>...

FLAGS:
    -h, --help       
            Prints help information

    -V, --version    
            Prints version information


ARGS:
    <SEQ>          
            Specifies a range of targetted messages. The range follows the
            [RFC3501](https://datatracker.ietf.org/doc/html/rfc3501#section-9) format: `1:5` matches messages with
            sequence number between 1 and 5, `1,5` matches messages with sequence number 1 or 5, * matches all messages.
    <FLAGS…>...    
            IMAP flags. Flags are case-insensitive, and they do not need to be prefixed with `\`.
```

For example:

```sh
himalaya flag remove 42 seen recent
```
