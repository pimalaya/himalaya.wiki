## Autocomplete uids

```sh
himalaya -o json list | jq '.response[].uid' | fzf
```

*[Source](https://github.com/soywod/himalaya/issues/101#issuecomment-821261871)*

## Fish shell uid completion

```sh
complete -f -c himalaya -n "__fish_seen_subcommand_from copy delete read reply" -a "(himalaya -o json list | jq -r '.response[]| [.uid, .sender + \" ✹ \" + .subject]|@tsv')"
```

*[Source](https://github.com/soywod/himalaya/issues/101#issuecomment-821824084)*
