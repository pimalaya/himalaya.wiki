Lists accounts defined in the [config
file](./Configuration:config-file).

## Usage

```
himalaya accounts [OPTIONS]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -w, --max-width <INT>    Defines a maximum width for the table
```

### JSON

```console
$ himalaya --output json accounts
```

```json
[
  {
    "name": "gmail",
    "backend": "imap",
    "default": false
  },
  {
    "name": "posteo",
    "backend": "maildir",
    "default": true
  }
]
```
