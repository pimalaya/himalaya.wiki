Appends flags to the target email(s).

## Usage

```
himalaya flag add <IDS> <FLAGS…>...

FLAGS:
    -h, --help
            Prints help information

    -V, --version
            Prints version information


ARGS:
    <IDS>
            Specifies a range of emails. The range follows the RFC3501 format.

    <FLAGS…>...
            Flags are case-insensitive, and they do not need to be prefixed with `\`.
```

### Examples

```console
$ himalaya flag add 42 seen recent
```
