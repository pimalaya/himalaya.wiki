![image](https://user-images.githubusercontent.com/10437171/104848169-0e432000-58e4-11eb-8410-05f0404c0d99.png)

## Usage

```
himalaya mailboxes

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information
```

### JSON

```sh
himalaya --output json mailboxes
```

The output follows this structure:

```rust
struct Response {
    response: Vec<Mbox>
}

struct Mbox {
    delim: String,
    name: String,
    attributes: Vec<String>,
}
```

For example:

```json
{
  "response": [
    {
      "delim": ".",
      "name": "INBOX",
      "attributes": []
    },
    {
      "delim": ".",
      "name": "Archives.2020",
      "attributes": []
    },
    "…"
  ]
}
```
