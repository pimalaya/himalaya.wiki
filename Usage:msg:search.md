![image](https://user-images.githubusercontent.com/10437171/115143947-46284380-a04a-11eb-91c4-275dfc1dc7a0.png)

## Usage

```
himalaya sort [OPTIONS] --criteria <CRITERION:ORDER>... [-- <QUERY>...]

FLAGS:
    -h, --help       
            Prints help information

    -V, --version    
            Prints version information


OPTIONS:
    -c, --criteria <CRITERION:ORDER>...    
            Defines the message sorting preferences [possible values: arrival, arrival:asc, arrival:desc, cc, cc:asc,
            cc:desc, date, date:asc, date:desc, from, from:asc, from:desc, size, size:asc, size:desc, subject,
            subject:asc, subject:desc, to, to:asc, to:desc]
    -w, --max-width <INT>                  
            Defines a maximum width for the table

    -p, --page <INT>                       
            Page number [default: 0]

    -s, --size <INT>                       
            Page size


ARGS:
    <QUERY>...    
            The IMAP query format follows the [RFC3501](https://tools.ietf.org/html/rfc3501#section-6.4.4). The query is
            case-insensitive. [default: ALL]
```

Himalaya uses the IMAP query system from the
[RFC3501](https://tools.ietf.org/html/rfc3501#section-6.4.4). Here an extract
of what you can use to compose your query:

```
ALL
   All messages in the mailbox; the default initial key for
   ANDing.

ANSWERED
   Messages with the \Answered flag set.

BEFORE <date>
   Messages whose internal date (disregarding time and timezone)
   is earlier than the specified date.

BODY <string>
   Messages that contain the specified string in the body of the
   message.

DELETED
   Messages with the \Deleted flag set.

FROM <string>
   Messages that contain the specified string in the envelope
   structure's FROM field.

HEADER <field-name> <string>
   Messages that have a header with the specified field-name (as
   defined in [RFC-2822]) and that contains the specified string
   in the text of the header (what comes after the colon).  If the
   string to search is zero-length, this matches all messages that
   have a header line with the specified field-name regardless of
   the contents.

NEW
   Messages that have the \Recent flag set but not the \Seen flag.
   This is functionally equivalent to "(RECENT UNSEEN)".

NOT <search-key>
   Messages that do not match the specified search key.

OR <search-key1> <search-key2>
   Messages that match either search key.

RECENT
   Messages that have the \Recent flag set.

SEEN
   Messages that have the \Seen flag set.

SUBJECT <string>
   Messages that contain the specified string in the envelope
   structure's SUBJECT field.

TEXT <string>
   Messages that contain the specified string in the header or
   body of the message.

TO <string>
   Messages that contain the specified string in the envelope
   structure's TO field.
```

For example:

```sh
# With a specific page size
himalaya search --page-size 20 all

# With a specific page
himalaya search --page 3 all

# All emails without pagination
himalaya search --page-size 0 all 

# New emails
himalaya search new

# Matching a subject
himalaya search subject himalaya

# Not seen from GitHub
himalaya search not seen from github
```

### JSON

```sh
himalaya --output json search all
```

The output follows this structure:

```rust
struct Response {
    response: Vec<Msg>
}

struct Msg {
    uid: u32,
    flags: Vec<Flag>,
    subject: String,
    sender: String,
    date: DateTime,
}

pub enum Flag {
    Seen,
    Answered,
    Flagged,
    Deleted,
    Draft,
    Recent,
    MayCreate,
    Custom(String),
}
```

For example:

```json
{
  "response": [
    {
      "uid": 1234,
      "flags": ["NonJunk"],
      "subject": "Mail subject",
      "sender": "The Sender",
      "date": "2021-04-18 11:35:33"
    },
    {
      "uid": 6789,
      "flags": ["Seen"],
      "subject": "Mail subject 2",
      "sender": "The Sender 2",
      "date": "2021-04-19 14:16:31"
    }
    "…"
  ]
}
```
