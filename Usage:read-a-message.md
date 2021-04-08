```bash
himalaya-read 
Reads text bodies of a message

USAGE:
    himalaya read [FLAGS] [OPTIONS] <UID>

FLAGS:
    -h, --help       Prints help information
    -r, --raw        Reads raw message
    -V, --version    Prints version information

OPTIONS:
    -t, --mime-type <MIME>    MIME type to use [default: plain]  [possible values: plain, html]

ARGS:
    <UID>    Specifies the targetted message
```

- `--mime-type plain` prints the text/plain part of a message
- `--mime-type html` prints the text/html part of a message
- `--raw` prints the raw message as utf8 string (`--mime-type` is not taken
  into consideration there)
