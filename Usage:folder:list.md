Lists folders.

## Usage

```
himalaya folders [OPTIONS]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -w, --max-width <INT>    Defines a maximum width for the table
```

### JSON

```console
$ himalaya --output json folders
```

```json
[
  {
    "delim": ".",
    "name": "INBOX",
    "desc": "HasNoChildren"
  },
  {
    "delim": ".",
    "name": "Archives.2020",
    "desc": "HasNoChildren, Sent"
  }
]
```
