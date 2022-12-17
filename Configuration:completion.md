To set up the completion, you need to execute the command `completion`. This
command prints a generated script to the stdout. You will have to manually save
and source it. For example:

### Bash

```console
himalaya completion bash > himalaya-completions.bash
```

```console
# ~/.bashrc

source himalaya-completions.bash
```

### Fish

```console
himalaya completion fish > himalaya.fish
mv himalaya.fish ~/.config/fish/completions/
```

## Usage

```
USAGE:
    himalaya completion <shell>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <shell>     [possible values: zsh, bash, fish, powershell, elvish]
```
