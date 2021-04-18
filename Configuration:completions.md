To set up the completion, you need to execute the command `completion`. This
command prints a generated script to the stdout. You will have to manually save
and source it. For example:

```sh
himalaya completion bash > himalaya-completions.bash
```

```sh
# ~/.bashrc

source himalaya-completions.bash
```

## Usage

```
Generates the completion script for the given shell

USAGE:
    himalaya completion <shell>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

ARGS:
    <shell>     [possible values: bash, zsh, fish]
```
