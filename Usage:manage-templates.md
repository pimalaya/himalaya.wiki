Himalaya can manage email templates with the command `template` and
the subcommands `new`, `forward`, `reply`, `save` and `send`.

## New template

Generates a template for writing a new email and prints it to the
standard output. The template builds the `From` and the signature from
your [configuration](./Configuration).

```shell
$ himalaya template new
```

### Options

#### `-H|--header`

Overrides the template headers. A header should be in a form
`KEY:VAL`. If the value contains spaces then the option needs to be
quoted:

```shell
$ himalaya template new -H "Subject:Overrides subject"
```

#### `-b|--body`

Overrides the entire template body.

```shell
$ himalaya template new -b "New body"
```

## Forward template

Generates a template for forwarding an email and prints it to the
standard output.

The `template forward` command takes the same options as the `template
new` command, plus an `id` argument. The `id` represents the
identifier of the email from which the forward template will be built
from.

```shell
$ himalaya template forward 42
```

## Reply template

Generates a template for replying to an email and prints it to the
standard output.

The `template reply` command takes the same options as the `template
forward` command, plus:

#### `-a|--all`

Includes all recipients in the template. The `Cc` addresses are also
transfered.

```shell
$ himalaya template reply -a 42
```

## Save template

Reads a template from the standard input, compiles it into a valid
MIME Message and saves it to the selected folder.

```shell
$ cat ~/template.eml | himalaya --folder Archives template save
$ himalaya --folder Archives template save < ~/template.eml
```

## Send template

Reads a template from the standard input, compiles it into a valid
MIME Message and sends it using the `sender` defined in your
[configuration](./Configuration) for the selected account.

```shell
$ cat ~/template.eml | himalaya template send
$ himalaya template send < ~/template.eml
```
