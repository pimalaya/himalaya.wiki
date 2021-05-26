If you already have [Nix](https://serokell.io/blog/what-is-nix) installed, run the following command
to install Himalaya to your home directory:

```sh
# Without Flakes
nix-env -if https://github.com/soywod/himalaya/archive/master.tar.gz
# Or, `nix-env -if .` from within the source tree checkout

# With Flakes (and the `nix profile` command)
nix profile install github:soywod/himalaya
# Or, `nix profile install` from within the source tree checkout
```

Alternatively, if you use Nix with [Flakes](https://nixos.wiki/wiki/Flakes) enabled,
you can directly run Himalaya without installing it:

```sh
nix run github:soywod/himalaya
# Or, `nix run` from within the source tree checkout
```

## Development environment

To enter a development shell,

```sh
nix develop
```

From here, you have access to all the development tools (Rust compiler, cargo,
rust language server, code formatter…) necessary to hack on Himalaya. 

If you use VSCode, simply open this project folder and accept the workspace
extension recommendations.

## Troubleshooting

- See [this
  discussion](https://github.com/soywod/himalaya/pull/76#discussion_r609710097)
  if you get the `hash mismatch in fixed-output derivation` error.
