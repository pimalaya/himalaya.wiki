![image](https://user-images.githubusercontent.com/10437171/138774902-7b9de5a3-93eb-44b0-8cfb-6d2e11e3b1aa.png)

## Usage

```
himalaya list [OPTIONS]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -w, --max-width <INT>    Defines a maximum width for the table
    -p, --page <INT>         Page number [default: 0]
    -s, --size <INT>         Page size
```

For example:

```sh
himalaya list

# With a specific page size
himalaya list --page-size 20

# With a specific page
himalaya list --page 3

# All emails without pagination
himalaya list --page-size 0

```

### JSON

```sh
himalaya --output json list
```

The output follows this structure:

```rust
struct Response {
    response: Msg[]
}

struct Msg {
    id: number,
    flags: Flag[],
    subject: string,
    sender: string,
    date: string,
}

enum Flag {
    Seen,
    Answered,
    Flagged,
    Deleted,
    Draft,
    Recent,
    MayCreate,
    Custom(string),
}
```

For example:

```json
{
  "response": [
    {
      "id": 1234,
      "flags": ["NonJunk"],
      "subject": "Mail subject",
      "sender": "The Sender",
      "date": "2021-04-18 11:35:33"
    },
    {
      "id": 6789,
      "flags": ["Seen"],
      "subject": "Mail subject 2",
      "sender": "The Sender 2",
      "date": "2021-04-19 14:16:31"
    }
  ]
}
```
