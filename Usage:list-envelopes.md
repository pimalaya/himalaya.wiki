Himalaya can list envelopes belonging to a folder with the commands
`list`, `search` and `sort`. Five properties are displayed:

* `id`: represents the id of the envelope
* `flags`: represents the flags of the envelope
* `subject`: represents the subject of the envelope
* `sender`: represents the name (or the email address in case the name
  is empty) of the first sender of the envelope
* `date`: represents the sent date of the envelope

## List

Lists paginated envelopes.

### Options

#### `-s|--page-size`

Customizes the pagination size. Defaults to 10, which means 10
envelopes can be displayed at the same time. This option overrides the
config option `email-listing-page-size`.

```shell
$ himalaya list -s 50
```

#### `-p|--page`

Customizes the current page being displayed. Defaults to 1.

```shell
$ himalaya list -p 5
```

#### `-w|--max-width`

Represents the maximum width (in pixels) of the table. This option is
particularly useful for CLI-based clients (for example the [Vim
plugin](https://git.sr.ht/~soywod/himalaya-vim)): it prevents the
table to overflow its parent container (tab/window/buffer).

```shell
$ himalaya list -w 50
```

## Search

Filters and list envelopes according to the given query.

The `search` command takes the same options as the `list` command, plus:

### Option

#### `query`

Filters envelopes according to the given query as last
argument(s). The query API changes depending on the backend set up for
the current account:

##### IMAP

The query system is based on the
[RFC3501](https://tools.ietf.org/html/rfc3501#section-6.4.4). Here an
extract of what can be used to compose a valid query:

```man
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

```shell
himalaya search not seen from github
```

##### Maildir

The query system is not yet implemented for the maildir backend.

##### Notmuch

The query is forwarded directly to the notmuch lib, which means you
can use everything from the
[notmuch](https://notmuchmail.org/manpages/notmuch-search-terms-7/)
documentation:

```man
body:<word-or-quoted-phrase>
       Match terms in the body of messages.

from:<name-or-address> or from:/<regex>/
       The from: prefix is used to match the name  or  address  of  the
       sender of an email message.

to:<name-or-address>
       The  to:  prefix  is used to match the names or addresses of any
       recipient of an email message, (whether To, Cc, or Bcc).

subject:<word-or-quoted-phrase> or subject:/<regex>/
       Any term prefixed with subject: will match only  text  from  the
       subject  of  an  email. Searching for a phrase in the subject is
       supported by including quotation marks around the phrase,  imme‐
       diately following subject:.

attachment:<word>
       The  attachment: prefix can be used to search for specific file‐
       names (or extensions) of attachments to email messages.

mimetype:<word>
       The mimetype: prefix will be used to match text  from  the  con‐
       tent-types  of MIME parts within email messages (as specified by
       the sender).

tag:<tag> or tag:/<regex>/ or is:<tag> or is:/<regex>/
       For tag: and is: valid tag values include inbox  and  unread  by
       default  for new messages added by notmuch-new(1) as well as any
       other tag values added manually with notmuch-tag(1).

id:<message-id> or mid:<message-id> or mid:/<regex>/
       For id: and mid:, message ID values are the literal contents  of
       the  Message-ID:  header of email messages, but without the '<',
       '>' delimiters.

thread:<thread-id>
       The thread: prefix can be used with the thread  ID  values  that
       are  generated internally by notmuch (and do not appear in email
       messages). These thread ID values can be seen in the first  col‐
       umn of output from notmuch-search(1)

thread:{<notmuch query>}
       Threads may be searched for indirectly by providing an arbitrary
       notmuch query in {}. For example, the following returns  threads
       containing  a  message from mallory and one (not necessarily the
       same message) with Subject containing the word "crypto".

          % notmuch search 'thread:"{from:mallory}" and thread:"{subject:crypto}"'

       The performance of such queries can vary wildly.  To  understand
       this, the user should think of the query thread:{<something>} as
       expanding to all of the thread IDs which match <something>; not‐
       much then performs a second search using the expanded query.

path:<directory-path> or path:<directory-path>/** or path:/<regex>/
       The path: prefix searches for email messages that are in partic‐
       ular directories within the mail store. The  directory  must  be
       specified  relative  to  the  top-level maildir (and without the
       leading slash). By default, path: matches messages in the speci‐
       fied  directory only. The "/**" suffix can be used to match mes‐
       sages in the specified directory and all its subdirectories  re‐
       cursively.  path:""  matches  messages  in  the root of the mail
       store and, likewise, path:** matches all messages.

       path: will find a message if any copy of that message is in  the
       specific directory.

folder:<maildir-folder> or folder:/<regex>/
       The  folder: prefix searches for email messages by maildir or MH
       folder. For MH-style folders, this is equivalent to  path:.  For
       maildir, this includes messages in the "new" and "cur" subdirec‐
       tories. The exact syntax for maildir  folders  depends  on  your
       mail  configuration.  For maildir++, folder:"" matches the inbox
       folder (which is the root in maildir++), other folder names  al‐
       ways  start  with ".", and nested folders are separated by "."s,
       such as folder:.classes.topology. For "file system" maildir, the
       inbox is typically folder:INBOX and nested folders are separated
       by slashes, such as folder:classes/topology.

       folder: will find a message if any copy of that  message  is  in
       the specific folder.

date:<since>..<until> or date:<date>
       The  date:  prefix  can  be used to restrict the results to only
       messages within a particular time  range  (based  on  the  Date:
       header).

       See  DATE AND TIME SEARCH below for details on the range expres‐
       sion, and supported syntax for <since> and <until> date and time
       expressions.

       The  time  range  can also be specified using timestamps without
       including the date prefix using a syntax of:

       <initial-timestamp>..<final-timestamp>

       Each timestamp is a number representing the  number  of  seconds
       since  1970-01-01 00:00:00 UTC. Specifying a time range this way
       is considered legacy and predates the date prefix.

lastmod:<initial-revision>..<final-revision>
       The lastmod: prefix can be used to restrict the  result  by  the
       database  revision  number  of  when messages were last modified
       (tags were added/removed or filenames changed). This is  usually
       used   in   conjunction   with   the  --uuid  argument  to  not‐
       much-search(1) to find messages that have changed since an  ear‐
       lier query.

query:<name>
       The  query:  prefix  allows queries to refer to previously saved
       queries added with notmuch-config(1).

property:<key>=<value>
       The property: prefix searches for  messages  with  a  particular
       <key>=<value>  property  pair. Properties are used internally by
       notmuch (and extensions) to add metadata to  messages.  A  given
       key  can  be  present  on a given message with several different
       values.  See notmuch-properties(7) for more details.
```

```shell
himalaya search tag:inbox and tag:work
```

## Sort

Filters and sorts envelopes according to the given query and criteria.

The `sort` command takes the same options as the `search` command,
plus:

### Options

#### `-c|--criterion`

Sorts the envelopes according to the given criterion. The criterion
API changes depending on the backend set up for the current account:

##### IMAP

Possible values:

* `arrival`, `arrival:asc`: sorts envelopes by arrival date
* `arrival:desc`: sorts envelopes by arrival date descending
* `cc`, `cc:asc`: sorts envelopes by cc
* `cc:desc`: sorts envelopes by cc descending
* `date`, `date:asc`: sorts envelopes by sent date
* `date:desc`: sorts envelopes by sent date descending
* `from`, `from:asc`: sorts envelopes by sender
* `from:desc`: sorts envelopes by sender descending
* `size`, `size:asc`: sorts envelopes by size
* `size:desc`: sorts envelopes by size descending
* `subject`, `subject:asc`: sorts envelopes by subject
* `subject:desc`: sorts envelopes by subject descending
* `to`, `to:asc`: sorts envelopes by recipient
* `to:desc`: sorts envelopes by recipient descending

```shell
himalaya sort -c arrival -c from not seen
```

##### Maildir

Criteria are not yet implemented for the maildir backend.

##### Notmuch

Criteria are not yet implemented for the notmuch backend.
