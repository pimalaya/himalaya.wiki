Sends a raw email using the sender defined in the [config
file](./Configuration:config-file).

## Usage

```
himalaya send [-- <raw>...]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <raw>...
```

### Examples

```console
$ himalaya send -- To: test@mail.com\r\n\r\nHello

# Using stdin
$ himalaya send < my-template.mail
$ cat my-template.mail | himalaya send
```
