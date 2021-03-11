## From binary

```bash
curl -sSL https://raw.githubusercontent.com/soywod/himalaya/master/install.sh | bash
```

*Linux, OSX and Windows are supported. See the [releases
section](https://github.com/soywod/himalaya/releases).*

## From sources

First you need to install the Rust development environment (see the [rust
installation
documentation](https://doc.rust-lang.org/cargo/getting-started/installation.html)):

```bash
curl https://sh.rustup.rs -sSf | sh
```

Then, you need to clone the repository and install dependencies:

```bash
git clone https://github.com/soywod/himalaya.git
cd himalaya
cargo check
```
