## From binary

```bash
curl -sSL https://raw.githubusercontent.com/soywod/himalaya/master/install.sh | bash
```

*Linux, OSX and Windows are supported. See the [releases
section](https://github.com/soywod/himalaya/releases).*

## From AUR

For example, using [`yay`](https://github.com/Jguer/yay):

```bash
yay -S himalaya-git
```

Or manually:

```bash
git clone https://aur.archlinux.org/himalaya-git.git
cd himalaya-git
makepkg -isc
```

*Thanks to [vestingz](https://github.com/vestingz) who created the repository.*

## Using Nix

```bash
nix-env -if https://github.com/soywod/himalaya/archive/master.tar.gz
```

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
