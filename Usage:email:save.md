Saves a raw email to the target folder.

## Usage

```
himalaya save [-- <raw>...]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <raw>...
```

### Examples

```console
$ himalaya save -- From: test@mail.com\r\n\r\nHello

# Saves to the custom folder
$ himalaya --folder Sent save -- From: test@mail.com\r\n\r\nHello
```
