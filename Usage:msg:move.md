![image](https://user-images.githubusercontent.com/10437171/115159392-31bc6900-a093-11eb-95bf-e9ca5b88d1e5.png)

## Usage

```
himalaya move <UID> [TARGET]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <UID>       Specifies the targetted message
    <TARGET>    Specifies the targetted mailbox
```

For example:

```sh
himalaya move 42 Drafts
```

### JSON

```sh
himalaya --output json move 42 Drafts
```

The output follows this structure:

```rust
struct Response {
    response: String
}
```

For example:

```json
{
  "response": "Message 42 successfully moved to folder `Drafts`"
}
```
