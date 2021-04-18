![image](https://user-images.githubusercontent.com/10437171/115144003-8a1b4880-a04a-11eb-80d2-245027e28591.png)

## Usage

```
himalaya list [OPTIONS]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -p, --page <INT>    Page number [default: 0]
    -s, --size <INT>    Page size [default: 10]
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
    response: Vec<Msg>
}

struct Msg {
    uid: u32,
    flags: Vec<Flag>,
    subject: String,
    sender: String,
    date: DateTime,
}

pub enum Flag {
    Seen,
    Answered,
    Flagged,
    Deleted,
    Draft,
    Recent,
    MayCreate,
    Custom(String),
}
```

For example:

```json
{
  "response": [
    {
      "uid": 1234,
      "flags": ["NonJunk"],
      "subject": "Mail subject",
      "sender": "The Sender",
      "date": "2021-04-18 11:35:33"
    },
    {
      "uid": 6789,
      "flags": ["Seen"],
      "subject": "Mail subject 2",
      "sender": "The Sender 2",
      "date": "2021-04-19 14:16:31"
    }
    "…"
  ]
}
```
