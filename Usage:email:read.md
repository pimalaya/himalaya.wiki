![image](https://user-images.githubusercontent.com/10437171/115144559-99e85c00-a04d-11eb-8ab3-0e3e3d5b64c6.png)

## Usage

```
himalaya read [FLAGS] [OPTIONS] <SEQ>

FLAGS:
    -h, --help       Prints help information
    -r, --raw        Reads raw message
    -V, --version    Prints version information

OPTIONS:
    -t, --mime-type <MIME>    MIME type to use [default: plain]  [possible values: plain, html]

ARGS:
    <SEQ>    Specifies the targetted message
```

For example:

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
