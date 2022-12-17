Himalaya logs are based on [`env_logger`](https://crates.io/crates/env_logger).
You can adjust the logs level with the environment variable `RUST_LOG`:

```console
RUST_LOG=debug himalaya
```

*Possible values: off (default), error, warn, info, debug, trace.*

You can also filter by module:

```console
RUST_LOG=himalaya::imap=debug himalaya
```

You can disable colors with the `RUST_LOG_STYLE` environment variable:

```console
RUST_LOG=debug RUST_LOG_STYLE=never himalaya
```

*Possible values: auto, always, never.*

Logs are written to the `stderr`, which means that you can redirect them easily
to a file:

```console
RUST_LOG=debug himalaya 2>/tmp/himalaya.log
```
