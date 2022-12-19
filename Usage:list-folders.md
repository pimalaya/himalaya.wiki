Himalaya can list folders belonging to an account. Three properties
are displayed:

* `delim`: represents the folder hierarchy delimiter
* `name`: represents the name of the folder
* `desc`: represents the description of the folder

### Options

#### `-w|--max-width`

Represents the maximum width (in pixels) of the table. This option is
particularly useful for CLI-based clients (for example the [Vim
plugin](https://git.sr.ht/~soywod/himalaya-vim)): it prevents the
table to overflow its parent container (tab/window/buffer).

```shell
$ himalaya folders -w 50
```
