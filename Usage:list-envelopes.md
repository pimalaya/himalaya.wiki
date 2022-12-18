Himalaya can list envelopes belonging to a folder. Five properties are
displayed:

* `id`: represents the id of the envelope
* `flags`: represents the flags of the envelope
* `subject`: represents the subject of the envelope
* `sender`: represents the name (or the email address in case the name
  is empty) of the first sender of the envelope
* `date`: represents the sent date of the envelope

## Options

### `-s|--page-size`

Customizes the pagination size. Defaults to 10, which means 10
envelopes can be displayed at the same time. This option overrides the
config option `email-listing-page-size`.

```shell
$ himalaya envelopes -s 50
```

### `-p|--page`

Customizes the current page being displayed. Defaults to 1.

```shell
$ himalaya envelopes -p 5
```

### `-w|--max-width`

Represents the maximum width (in pixels) of the table. This option is
particularly useful for CLI-based clients (for example the [Vim
plugin](https://git.sr.ht/~soywod/himalaya-vim)): it prevents the
table to overflow its parent container (tab/window/buffer).

```shell
$ himalaya envelopes -w 50
```
