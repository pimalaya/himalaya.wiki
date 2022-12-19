Himalaya can write emails with the commands `write` (or `new`),
`forward` and `reply` using templates. A template is a pseudo-email
following this format:

```eml
Header1: val1
Header2: val2
Header3: val3
…

Body
```

Headers are located at the top of the template, whereas the body is
located at the bottom of the template. Headers and body **need** to be
separated by an empty new line.

## Headers

Templates accept 8 headers:

* `Message-ID`: represents the email identifier (you usually do not
  need to set up it manually)
* `In-Reply-To`: represents the identifier of the replied email
* `Subject`: represents the subject of the email
* `From`: represents the mailbox of the sender
* `To`: represents the mailboxes of the receivers
* `Reply-To`: represents the mailbox the receiver should reply to
  instead of the `From` header
* `Cc`: represents the mailboxes of the other receivers (carbon copy)
* `Bcc`: represents the mailboxes of the other hidden receivers (blind
  carbon copy)
  
A mailbox can be:

* a single email address `user@domain`
* a named address `Name <user@domain>`
* a quoted named address `"Name" <user@domain>`

Multiple mailboxes are separated by a coma `,`: `user@domain, Name
<user@domain>, "Name" <user@domain>`.

## Body

Templates bodies can be simple strings. During the compilation they
are transformed into `text/plain` parts. So writing a template can be
as simple as:

```eml
From: alice@localhost
To: Bob <bob@localhost>
Subject: Hello from Himalaya

Hello, world!
```

Templates bodies can also be written in
[MML](https://www.gnu.org/software/emacs/manual/html_node/emacs-mime/MML-Definition.html)
(MIME Meta Language), which allows you to add multiple parts to your
email. It is useful for:

* adding multiparts
* adding attachments
* adding parts other than `text/plain`
* signing parts
* encrypting parts
* …

> The MML language is very simple. It looks a bit like an SGML
> application, but it’s not.
>
> The main concept of MML is the part. Each part can be of a different
> type or use a different charset. The way to delineate a part is with
> a ‘<#part ...>’ tag. Multipart parts can be introduced with the
> ‘<#multipart ...>’ tag. Parts are ended by the ‘<#/part>’ or
> ‘<#/multipart>’ tags. Parts started with the ‘<#part ...>’ tags are
> also closed by the next open tag.
>
> […]
>
> Each tag can contain zero or more parameters on the form
> ‘parameter=value’. The values may be enclosed in quotation marks,
> but that’s not necessary unless the value contains white space. So
> ‘filename=/home/user/#hello$^yes’ is perfectly valid.

```eml
From: alice@localhost
To: Bob <bob@localhost>
Subject: Hello from Himalaya

<#multipart type=mixed>
<#part filename=./examples/attachment.png disposition=inline>
<#multipart type=alternative>
This is a plain text part.
<#part type=text/enriched name=enriched.txt>
<center>This is a centered enriched part</center>
<#/multipart>
This is a new plain text part.
<#part disposition=attachment>
This plain text part is an attachment.
<#/multipart>
```

More examples are available at
[mime-msg-builder/examples](https://git.sr.ht/~soywod/mime-msg-builder/tree/master/item/examples).

*Note: the full API will be soon available.*

## Edition

Templates are edited using your default editor (the one specified in
the `$EDITOR` environment variable).

Once the editor exited, the following actions will be prompted:

```
(s)end, (e)dit, (l)ocal/(r)emote draft or (d)iscard?
```

- `s` compiles the template then sends the email
- `e` reopens your editor with the template
- `l` saves the template locally
- `r` saves the template remotely (in the draft folder)
- `d` discards the template

## Write or new

Writes a new email from scratch.

### Options

#### `-H|--header`

Overrides the template headers. A header should be in a form
`KEY:VAL`. If the value contains spaces then the option needs to be
quoted:

```shell
$ himalaya write -H "Subject:Overrides subject"
```

#### `-b|--body`

Overrides the entire template body.

```shell
$ himalaya write -b "New body"
```

## Forward

Forwards an email.

The `forward` command takes the same options as the `write` (or the
`new`) command, plus:

### Options

#### `id`

The `id` argument represents the identifier of the email from which
the forward template will be built from.

```shell
$ himalaya forward 42
```

## Reply

Replies to an email at one or more sender.

The `reply` command takes the same options as the `forward` command,
plus:

### Options

#### `-a|--all`

Replies to all recipients instead of the first one. The `Cc` addresses
are also transfered.

```shell
$ himalaya reply -a 42
```
