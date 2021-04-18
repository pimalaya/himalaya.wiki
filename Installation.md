<p align="center">
  <a href="./Home">&lt;&lt; Home</a>
  |
  <a href="./Configuration">Configuration &gt;&gt;</a>
</p>

## Pre-built binary

This is the simpliest way to install Himalaya:

```sh
# As root:
curl -sSL https://raw.githubusercontent.com/soywod/himalaya/master/install.sh | sudo sh

# As a regular user:
curl -sSL https://raw.githubusercontent.com/soywod/himalaya/master/install.sh | PREFIX=~/.local sh
```
Those commands install the latest binary from the [GitHub
releases](https://github.com/soywod/himalaya/releases) section.

*Linux, OSX and Windows are supported. Note that some features may not work as
expected on Windows.*

## [AUR](https://aur.archlinux.org/)

This installation mode is dedicated to Arch users. It compiles sources and
installs the binary on your system:

```bash
git clone https://aur.archlinux.org/himalaya-git.git
cd himalaya-git
makepkg -isc
```

If you use [`yay`](https://github.com/Jguer/yay), it is even simplier:

```bash
yay -S himalaya-git
```

*Thanks to [vestingz](https://github.com/vestingz) who created the repository.*

## Nix

[Nix](https://serokell.io/blog/what-is-nix) users might find this section
relevant.

If you already have Nix installed (without Flakes), run the following command
to install Himalaya to your home directory:

```sh
nix-env -if https://github.com/soywod/himalaya/archive/master.tar.gz
# Or, `nix-env -if .` from within the source tree checkout
```

Alternatively, if you use Nix with [Flakes](https://nixos.wiki/wiki/Flakes),
you can directly run Himalaya without installing it anywhere:

```sh
nix run github:soywod/himalaya
# Or, `nix run` from within the source tree checkout
```

#### Development environment

To enter a development shell,

```bash
nix develop
```

From here, you have access to all the development tools (Rust compiler, cargo,
rust language server, code formatter…) necessary to hack on Himalaya. 

If you use VSCode, simply open this project folder and accept the workspace
extension recommendations.

#### Troubleshooting

- See [this
  discussion](https://github.com/soywod/himalaya/pull/76#discussion_r609710097)
  if you get the `hash mismatch in fixed-output derivation` error.

## Build from sources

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

<p align="center">
  <a href="./Home">&lt;&lt; Home</a>
  |
  <a href="./Configuration">Configuration &gt;&gt;</a>
</p>
