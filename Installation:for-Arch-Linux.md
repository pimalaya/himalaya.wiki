This installation mode is dedicated to Arch users.

You can install `himalaya` from the community repository:

```sh
pacman -S himalaya
```

Or you can use the AUR package which compiles sources and
installs the binary on your system:

```sh
git clone https://aur.archlinux.org/himalaya-git.git
cd himalaya-git
makepkg -isc
```

If you use [`yay`](https://github.com/Jguer/yay), it is even simplier:

```sh
yay -S himalaya-git
```

*Thanks to [vestingz](https://github.com/vestingz) who created the repository.*
