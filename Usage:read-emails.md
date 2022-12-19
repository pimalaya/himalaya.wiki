Himalaya can read text bodies of emails. Email are selected using
their identifier.

### Options

#### `-t|--mime-type`

Changes the MIME type strategy used to read emails. Possible values
are:

* `plain`: tries to read all `text/plain` parts, if no part found then
  reads all `text/html` parts
* `plain-only` reads all `text/plain` parts only
* `html`: tries to read all `text/html` parts, if no part found then
  reads all `text/plain` parts
* `html-only` reads all `text/html` parts only

```shell
$ himalaya read -t html 42
```

#### `-s|--sanitize`

Sanitizes `text/plain` parts by cleaning and merging spaces, tabs, new
lines and `text/html` parts by removing HTML markup.

```shell
$ himalaya read -s 42
```

#### `-r|--raw`

Reads the raw email as an UTF-8 string.

```shell
$ himalaya read -r  42
```

#### `-H|--header`

Adds additional headers at the top of the read email. Those headers
are concatenated with the config's `email-reading-headers` ones.

```shell
$ himalaya read -H From -H To 42
```
