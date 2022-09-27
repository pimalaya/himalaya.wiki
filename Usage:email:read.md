Reads the content of the target email.

## Usage

```
himalaya read [FLAGS] [OPTIONS] <ID>

FLAGS:
        --help       Prints help information
    -r, --raw        Reads a raw email
    -V, --version    Prints version information

OPTIONS:
    -h, --header <STRING>...    Shows additional headers with the email
    -t, --mime-type <MIME>      MIME type to use [default: plain]  [possible values: plain, html]

ARGS:
    <ID>    Specifies the target email
```

### Examples

```sh
himalaya read 42

# Forcing text/html
himalaya read --mime-type html 42

# Raw message
himalaya read --raw 42
```

### JSON

```sh
himalaya --output json read 42
```

The output follows this structure:

```rust
struct Response {
    response: Content
}

struct Content {
    content: String
}
```

For example:

```json
{
  "response": {
    "content": "Body of the email in text/plain"
  }
}
```
