Himalaya can process emails with the commands `save` and `send`.

## Save

Reads a raw email from the standard input and saves it to the selected
folder.

```shell
$ cat ~/draft.eml | himalaya --folder Archives save
$ himalaya --folder Archives save < ~/draft.eml
```

## Send

Reads a raw email from the standard input and sends it using the
`sender` defined in your [configuration](./Configuration) for the
selected account.

```shell
$ cat ~/draft.eml | himalaya send
$ himalaya send < ~/draft.eml
```
