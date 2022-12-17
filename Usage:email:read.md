Reads the text content of the target email.

## Usage

```
himalaya read [FLAGS] [OPTIONS] <ID>

FLAGS:
        --help       Prints help information
    -r, --raw        Reads a raw email
    -V, --version    Prints version information

OPTIONS:
    -h, --header <STRING>...    Shows additional headers with the email
    -t, --mime-type <MIME>      MIME type to use [default: plain]  [possible values: plain, html]

ARGS:
    <ID>    Specifies the target email
```

### Examples

```console
$ himalaya read 42

# Reads only text/html parts
$ himalaya read --mime-type html 42

# Prepends the content with specific headers
$ himalaya read -h Subject -h From 42

# Reads the raw email
$ himalaya read --raw 42
```
