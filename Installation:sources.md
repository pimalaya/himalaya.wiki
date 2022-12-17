Himalaya can be installed from sources.

First you need to install the Rust development environment (see the
[rust installation
documentation](https://doc.rust-lang.org/cargo/getting-started/installation.html)):

```console
curl https://sh.rustup.rs -sSf | sh
```

Then, you need to clone the repository and install dependencies:

```console
git clone https://github.com/soywod/himalaya.git
cd himalaya
cargo check
```

Now, you can build Himalaya:

```console
cargo build --release
```

*Note: binaries are available in the `target/release` folder.*

## Troubleshooting

### Could not compile `autocfg`

On aarch64, compiling autocfg will exhaust all available memory and
rustcc will be killed by OS. You need to update `llvm-libs` to the
latest version to solve this problem. This is a [llvm
bug](https://github.com/ziglang/zig/issues/8597#issuecomment-857371319).

### Failed to run custom build command for `openssl-sys v0.9.63`

Install `openssl-devel` or `openssl-dev`.
