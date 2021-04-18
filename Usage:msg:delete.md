![image](https://user-images.githubusercontent.com/10437171/115159470-865fe400-a093-11eb-9482-7d91c20b8647.png)

## Usage

```
himalaya delete <UID>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <UID>       Specifies the targetted message
```

For example:

```sh
himalaya delete 42

# Delete from a specific mailbox
himalaya --mailbox Sent delete 42

# Delete a sequence of message
himalaya delete 42,45,49

# Delete a range of message
himalaya delete 42:49

# Delete all messages
himalaya delete 1:\*
```

*See the [RFC](https://tools.ietf.org/html/rfc3501#section-9) for more
information about sequence sets.*

### JSON

```sh
himalaya --output json delete 42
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
  "response": "Message 42 successfully deleted"
}
```
