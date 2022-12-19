## Common options

*Note: common options needs to be set before any command.*

#### `-c|--config`

Uses a specific config file location instead of the default ones. This
option takes a path as an argument. The path is shell expanded, which
means it can contain `~` and environment variables.

#### `-a|--account`

Selects a specific account. The account names correspond to the TOML
sections defined in your config file. By default (when the option is
omitted), it selects the first default account. A default account is
an account with the property `default = true` set.

#### `-o|--output`

Customizes the output format:

* `plain` (default): displays single resource as a string and multiple
  resources as a table
* `json` displays single resource in as object and multiple resources
  as an array of objects
  
#### `-l|--log-level`

Defines the log level of the application:

* `info` (default): displays only data to the stdout
* `error`: displays data to the stdout and errors to the stderr
* `warn`: displays data to the stdout and warnings to the stderr
* `debug`: displays data to the stdout and debug to the stderr
* `trace`: displays data to the stdout and traces to the stderr

*Warning: trace level can be very verbose!*

The log level can also be set with the environment variable
[`RUST_LOG`](https://github.com/rust-cli/env_logger/):

```shell
$ himalaya -l debug
$ RUST_LOG=debug himalaya
```

#### `-C|--color`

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
* [List folders](./Usage:list-folders)
* [List envelopes](./Usage:list-envelopes)
* [Read emails](./Usage:read-emails)
* [Write emails](./Usage:write-emails)
* [Save/send emails](./Usage:save-send-emails)
* [Download emails attachments](./Usage:download-emails-attachments)
* [Copy/move/delete emails](./Usage:copy-move-delete-emails)
* [Add/set/remove flags](./Usage:add-set-remove-flags)
* [Real-time notifications](./Usage:real-time-notifications)
* [Generate emails templates](./Usage:generate-templates)
* [Generate completion scripts](./Usage:completion)
* [Generate man pages](./Usage:man)
