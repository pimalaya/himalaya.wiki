Himalaya can list accounts defined in the [config
file](./Configuration:config-file) with the command `himalaya
accounts`. Three properties are displayed:

* `name`: represents the name of the account (the TOML section)
* `backend`: represents the value of the `backend` option
* `default`: represents the defaultness of the account (true if the
  option `default = true` is set, false otherwise)

### Options

#### `-w|--max-width`

Represents the maximum width (in pixels) of the table. This option is
particularly useful for CLI-based clients (for example the [Vim
plugin](https://git.sr.ht/~soywod/himalaya-vim)): it prevents the
table to overflow its parent container (tab/window/buffer).

```shell
$ himalaya accounts -w 50
```
