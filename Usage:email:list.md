Lists paginated envelopes contained in the target folder.

## Usage

```
himalaya list [OPTIONS]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -w, --max-width <INT>    Defines a maximum width for the table
    -p, --page <INT>         Page number [default: 1]
    -s, --size <INT>         Page size
```

### Examples

```console
$ himalaya list

# With a specific page size
$ himalaya list --size 20

# With a specific page
$ himalaya list --page 3

# All emails without pagination
$ himalaya list --size 0

```

### JSON

```console
$ himalaya --output json list
```

```json
[
  {
    "id": "1234",
    "internalId": "1234",
    "flags": ["NonJunk"],
    "subject": "Mail subject",
    "sender": "The Sender",
    "date": "2021-04-18 11:35:33"
  },
  {
    "id": "6789",
    "internalId": "6789",
    "flags": ["Seen"],
    "subject": "Mail subject 2",
    "sender": "The Sender 2",
    "date": "2021-04-19 14:16:31"
  }
]
```
