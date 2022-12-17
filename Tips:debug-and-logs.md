Himalaya logs are based on [`env_logger`](https://crates.io/crates/env_logger).
You can adjust the logs level with the environment variable `RUST_LOG`:

```shell
RUST_LOG=debug himalaya
```

*Possible values: off (default), error, warn, info, debug, trace.*

You can also filter by module:

```shell
RUST_LOG=himalaya::imap=debug himalaya
```

You can disable colors with the `RUST_LOG_STYLE` environment variable:

```shell
RUST_LOG=debug RUST_LOG_STYLE=never himalaya
```

*Possible values: auto, always, never.*

Logs are written to the `stderr`, which means that you can redirect them easily
to a file:

```shell
RUST_LOG=debug himalaya 2>/tmp/himalaya.log
```
