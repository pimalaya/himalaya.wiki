## Usage

### Plain

```sh
himalaya list

# With a specific page size (default: 10)
himalaya list --page-size 20

# With a specific page (default: 0)
himalaya list --page 3
```

![image](https://user-images.githubusercontent.com/10437171/115128560-eba5cd80-9fde-11eb-8981-c67e7e019a43.png)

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
