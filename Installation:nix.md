Himalaya can be installed with
[Nix](https://serokell.io/blog/what-is-nix):

```console
nix-env -i himalaya
```

You can also use the git repository for a more up-to-date (but less
stable) version:

```console
nix-env -if https://github.com/soywod/himalaya/archive/develop.tar.gz
# or, from within the source tree checkout
nix-env -if .
```

If you have the [Flakes](https://nixos.wiki/wiki/Flakes) feature
enabled:

```console
nix profile install himalaya
# or, from within the source tree checkout
nix profile install

# you can also run Himalaya directly without installing it:
nix run himalaya
```

## Development environment

To enter a development shell:

```console
nix-shell
# or, with the Flakes feature enabled
nix develop
```

From here, you have access to all the development tools (Rust
compiler, cargo, rust language server, code formatter…) necessary to
hack on Himalaya.

If you use VSCode, simply open this project folder and accept the
workspace extension recommendations.

## Troubleshooting

* See [this
  discussion](https://github.com/soywod/himalaya/pull/76#discussion_r609710097)
  if you get the `hash mismatch in fixed-output derivation` error.
