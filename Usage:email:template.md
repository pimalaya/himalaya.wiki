![image](https://user-images.githubusercontent.com/10437171/115160477-aa71f400-a098-11eb-8406-ee087fd6cad4.png)

Generates a message template.

## Usage

```
himalaya template <SUBCOMMAND>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

SUBCOMMANDS:
    forward    Generates a forward message template
    help       Prints this message or the help of the given subcommand(s)
    new        Generates a new message template
    reply      Generates a reply message template
    save       Saves a message based on the given template
    send       Sends a message based on the given template
```

For example:

```sh
himalaya template new

# Generate a reply-to-all template
himalaya template reply --all

# Generate a forward template
himalaya template forward
```

### JSON

```sh
himalaya --output json read 42
```

The output follows this structure:

```rust
struct Response {
    response: Template
}

struct Template {
    template: String
}
```

For example:

```json
{
  "response": {
    "template": "From: test@mail.com\r\n\r\n\nRegards,"
  }
}
```
