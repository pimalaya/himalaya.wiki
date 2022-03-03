## Usage

```
himalaya accounts [OPTIONS]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -w, --max-width <INT>    Defines a maximum width for the table
```

### JSON

```sh
himalaya --output json accounts
```

It returns a list of `Account`:

```rust
pub struct Account {
    /// Represents the account name.
    pub name: String,

    /// Represents the backend name of the account.
    pub backend: String,

    /// Represents the default state of the account.
    pub default: bool,
}
```

For example:

```json
[
  {
    "name": "gmail",
    "backend": "imap",
    "default": false
  },
  {
    "name": "posteo",
    "backend": "maildir",
    "default": true
  }
]
```
