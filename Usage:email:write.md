![image](https://user-images.githubusercontent.com/10437171/115144749-b1741480-a04e-11eb-861a-cf6d9dd52bde.png)

Himalaya allows you to compose emails by opening your default editor (the one
specified in the `$EDITOR` environment variable). The email is in a raw format,
it means that you have headers at the top and the body at the bottom. The
headers and the body **NEED** to be separated by a new line, otherwise you will
get an error like `Unexpected newline in header key`. See the
[RFC822](https://tools.ietf.org/html/rfc822) for more information.

Once you exit your editor, you will be prompt the action to do with this draft:

```
(s)end, (d)raft, (e)dit or (q)uit?
```

- `s` sends the draft
- `d` saves the draft to the `Drafts` folder on the server
- `e` reopens your editor
- `q` exits the program without saving your draft

## Usage

```
himalaya write [FLAGS] [OPTIONS]

FLAGS:
    -e, --encrypt    Encrypts the message
    -h, --help       Prints help information
    -V, --version    Prints version information

OPTIONS:
    -a, --attachment <PATH>...    Adds attachment to the message
```

For example:

```sh
himalaya write

# With an attachments
himalaya write -a /tmp/document.pdf -a /tmp/screenshot.png
```
