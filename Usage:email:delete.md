Deletes the email(s) from the target folder.

*Warning: this command REALLY delete emails from the folder and cannot
be retrieved. If you want to soft delete emails,
[move](./Usage:email:move) it to your trash folder instead.*

## Usage

```
himalaya delete <IDS>

FLAGS:
    -h, --help
            Prints help information

    -V, --version
            Prints version information


ARGS:
    <IDS>
            Specifies a range of emails. The range follows the RFC3501 format.
```

### Examples

```console
$ himalaya delete 42

# Deletes from a specific folder
$ himalaya --folder Sent delete 42

# Delete a sequence of emails (IMAP backend only)
$ himalaya delete 42,45,49

# Delete a range of message (IMAP backend only)
$ himalaya delete 42:49

# Delete all messages (IMAP backend only)
$ himalaya delete 1:\*
```

*See the [RFC](https://tools.ietf.org/html/rfc3501#section-9) for more
information about sequence sets.*
