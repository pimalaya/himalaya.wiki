![image](https://user-images.githubusercontent.com/10437171/115159302-c5da0080-a092-11eb-82c1-ce964eaa8954.png)

## Usage

```
himalaya copy <UID> [TARGET]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <UID>       Specifies the targetted message
    <TARGET>    Specifies the targetted mailbox
```

For example:

```sh
himalaya copy 42 Drafts
```

### JSON

```sh
himalaya --output json copy 42 Drafts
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
  "response": "Message 42 successfully copied to folder `Drafts`"
}
```
