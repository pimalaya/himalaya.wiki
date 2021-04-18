First you need to install the Rust development environment (see the [rust
installation
documentation](https://doc.rust-lang.org/cargo/getting-started/installation.html)):

```sh
curl https://sh.rustup.rs -sSf | sh
```

Then, you need to clone the repository and install dependencies:

```bash
git clone https://github.com/soywod/himalaya.git
cd himalaya
cargo check
```

Now, you can build Himalaya:

```sh
cargo build --release
```

*Binaries are available in the `target/release` folder.*
