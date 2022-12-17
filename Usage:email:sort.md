Sorts paginated envelopes contained in the target folder matching the
given criteria and query.

Read the [search](./Usage:email:search) command before reading this
page.

## Usage

```
himalaya sort [OPTIONS] <QUERY>... --criterion <CRITERION:ORDER>...

FLAGS:
    -h, --help
            Prints help information

    -V, --version
            Prints version information


OPTIONS:
    -c, --criterion <CRITERION:ORDER>...
            Email sorting preferences [possible values: arrival, arrival:asc, arrival:desc, cc, cc:asc, cc:desc, date,
            date:asc, date:desc, from, from:asc, from:desc, size, size:asc, size:desc, subject, subject:asc,
            subject:desc, to, to:asc, to:desc]
    -w, --max-width <INT>
            Defines a maximum width for the table

    -p, --page <INT>
            Page number [default: 1]

    -s, --size <INT>
            Page size


ARGS:
    <QUERY>...
            The query system depends on the backend, see the wiki for more details
```

### IMAP

#### Examples

```console
# Sort all messages by subject
$ himalaya sort --page-size 20 --criterion subject all

# Sort new messages by arrival desc
$ himalaya sort --page 3 --criterion arrival:desc new
```

### Maildir

The query system is not yet implemented for the maildir backend.

### Notmuch

The query system is not yet implemented for the notmuch backend.

### JSON

```console
$ himalaya --output json sort --criterion subject all
```

```json
[
  {
    "id": "1234",
    "internalId": "1234",
    "flags": ["NonJunk"],
    "subject": "Mail subject",
    "sender": "The Sender",
    "date": "2021-04-18 11:35:33"
  },
  {
    "id": "6789",
    "internalId": "6789",
    "flags": ["Seen"],
    "subject": "Mail subject 2",
    "sender": "The Sender 2",
    "date": "2021-04-19 14:16:31"
  }
]
```
