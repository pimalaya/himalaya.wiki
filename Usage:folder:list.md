![image](https://user-images.githubusercontent.com/10437171/104848169-0e432000-58e4-11eb-8410-05f0404c0d99.png)

## Usage

```
Lists folders

USAGE:
    himalaya folders [OPTIONS]

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -w, --max-width <INT>    Defines a maximum width for the table
```

### JSON

```sh
himalaya --output json folders
```

#### Structure

```rust
pub struct Folder {
    /// Represents the folder hierarchie delimiter.
    pub delim: String,
    /// Represents the folder name.
    pub name: String,
    /// Represents the folder description.
    pub desc: String,
}
```

#### Example

```json
[
  {
    "delim": ".",
    "name": "INBOX",
    "desc": "HasNoChildren"
  },
  {
    "delim": ".",
    "name": "Archives.2020",
    "desc": "HasNoChildren, Sent"
  }
]
```
