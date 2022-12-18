Himalaya can generate completion scripts for various shells using the
command `himalaya completion <shell>`. This command prints a generated
script to the stdout. You will have to manually save and source
it. Available shells: `bash`, `elvish`, `fish`, `powershell`, `zsh`.

For example, for the [fish](https://fishshell.com/) shell:

```shell
$ himalaya completion fish > ~/.config/fish/completions/himalaya.fish
```
