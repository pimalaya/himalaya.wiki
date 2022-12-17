Generates an email template.

## Usage

```
himalaya template <SUBCOMMAND>

FLAGS:
    -h, --help       Prints help information
    -V, --version    Prints version information

SUBCOMMANDS:
    forward    Generates a template for forwarding an email
    help       Prints this message or the help of the given subcommand(s)
    new        Generates a template for a new email
    reply      Generates a template for replying to an email
    save       Saves an email based on the given template
    send       Sends an email based on the given template
```

### Examples

```console
# Generates a new template
$ himalaya template new

# Generate a reply-to-all template
himalaya template reply --all 42

# Generate a forward template
himalaya template forward 42
```
