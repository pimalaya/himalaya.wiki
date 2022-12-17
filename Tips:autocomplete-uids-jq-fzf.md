## Autocomplete uids

```console
himalaya -o json list | jq '.response[].uid' | fzf
```

*[Source](https://github.com/soywod/himalaya/issues/101#issuecomment-821261871)*

## Fish shell uid completion

```console
complete -k -f -c himalaya -n "__fish_seen_subcommand_from copy c delete d read r reply" -a "(himalaya -o json list | jq -r '.response[]| [.uid, .sender + \" ✹ \" + .subject]|@tsv')"
```
with flags : 

```console
complete -k -f -c himalaya -n "__fish_seen_subcommand_from copy delete d read r reply" -a "(himalaya -o json list --size 40 | jq -r 'def fl(\$k): def seen(\$k): if \$k|index(\"Seen\") then \"  \" else \"s \" end; def answered(\$k): if \$k|index(\"Answered\") then \"a \" else \"  \" end;  seen(\$k)+answered(\$k); .response[]| [.uid, fl(.flags)+.sender+\" ✹ \"+.subject]|@tsv')"
```

*[Source](https://github.com/soywod/himalaya/issues/101#issuecomment-821824084)*

## Fish shell mailbox completion

```console
complete -k -f -c himalaya -s m -l mailbox -a "(himalaya -o json mailboxes | jq -r '.response[].name')"
```
