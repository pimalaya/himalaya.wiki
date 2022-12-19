Himalaya can process emails with the commands `save` and `send`.

## Save

Reads a raw email from the standard input and saves it to the selected
folder.

```shell
$ cat ~/email.eml | himalaya --folder Archives save
$ himalaya --folder Archives save < ~/email.eml
```

## Send

Reads a raw email from the standard input and sends it using the
`sender` defined in your [configuration](./Configuration) for the
selected account.

```shell
$ cat ~/email.eml | himalaya send
$ himalaya send < ~/email.eml
```
