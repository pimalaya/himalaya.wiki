![image](https://user-images.githubusercontent.com/10437171/104848169-0e432000-58e4-11eb-8410-05f0404c0d99.png)

## Usage

```
himalaya mailboxes [OPTIONS]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -w, --max-width <INT>    Defines a maximum width for the table
```

### JSON

```sh
himalaya --output json mailboxes
```

The output follows this structure:

```rust
struct Response {
    response: Mbox[],
}

struct Mbox {
    delim: string,
    name: string,
    attributes: string[],
}
```

For example:

```json
{
  "response": [
    {
      "delim": ".",
      "name": "INBOX",
      "attrs": ["\\HasNoChildren"]
    },
    {
      "delim": ".",
      "name": "Archives.2020",
      "attrs": ["\\HasNoChildren", "\\Sent"]
    }
  ]
}
```
