Himalaya can manage email flags with the commands `add`, `set` and
`remove`.

Available flags are:

* `seen`: represents the flag for emails already read
* `answered` or `replied`: represents the flag for email already
  replied
* `flagged`: represents the flag for important emails
* `deleted` or `trashed`: represents the flag for emails to delete
* `draft`: represents the flag for draft emails (templates)
* `recent`: represents the flag for recent emails (a recent email is
  an email that has just been added to a folder)
* any other string: represents a custom flag

Flags not belonging 

## Add

Appends flags to an email selected by its identifier.

```shell
$ himalaya flag add 42 seen recent
```

## Set

Replaces flags of an email selected by its identifier.

```shell
$ himalaya flag set 42 seen recent
```

## Remove

Removes flags from an email selected by its identifier.

```shell
$ himalaya flag remove 42 seen recent
```
