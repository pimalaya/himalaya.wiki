## Disable colors

Himalaya uses [`termcolor`](https://github.com/BurntSushi/termcolor) to colorize output.

> Currently, termcolor will inspect the `TERM` and `NO_COLOR` environment variables:
>
> - If `NO_COLOR` is set to any value, then colors will be suppressed.
> - If `TERM` is set to dumb, then colors will be suppressed.
> - In non-Windows environments, if `TERM` is not set, then colors will be suppressed.

Additionally, colors are suppressed when the terminal is not a TTY.
