## Common options

*Note: common options needs to be set before any command.*

### `-c|--config`

Uses a specific config file location instead of the default ones. This
option takes a path as an argument. The path is shell expanded, which
means it can contain `~` and environment variables.

### `-o|--output`

Customizes the output format:

* `plain` (default): displays single resource as a string and multiple
  resources as a table
* `json` displays single resource in as object and multiple resources
  as an array of objects

### `-C|--color`

Controls whenever colors should be used or not. The default setting is
`auto`, which means himalaya will try to guess when to use colors. For
example, if himalaya is printing to a terminal, then it will use
colors, but if it is redirected to a file or a pipe, then it will
suppress color output. Himalaya will suppress color output in some
other circumstances as well. For example, if the `$TERM` environment
variable is not set or set to `dumb`, then Himalaya will not use
colors.

The possible values for this option are:
          
* `auto` (default): Himalaya tries to be smart
* `never`: colors will never be used
* `always`: colors will always be used regardless of where output is sent
* `ansi`: like `always`, but emits ANSI escapes (even in a Windows
  console)
		  
*Note: this option has no effect when used with `--output json`.*

## Commands

* [List accounts](./Usage:list-accounts)
