![image](https://user-images.githubusercontent.com/10437171/115145796-aec7ee00-a053-11eb-8dc4-e6cb3ad9f49f.png)

Downloads all attachments to the [`downloads-dir`](./Configuration) defined in your
configuration.

## Usage

```
himalaya attachments <SEQ>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <SEQ>    Specifies the targetted message
```

For example:

```sh
himalaya attachments 42
```

### JSON

```sh
himalaya --output json attachments 42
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
  "response": "3 attachment(s) successfully downloaded"
}
```
