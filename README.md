# dotfiles

My dotfiles, managed with [chezmoi](https://www.chezmoi.io/).

No secrets are stored here: every file is scanned with [gitleaks](https://github.com/gitleaks/gitleaks) before it's committed.

## Restore

```sh
chezmoi init --apply git@github.com:bounteous17/dotfiles.git
```

## Gentoo system config

Gentoo `/etc/portage` configuration is mirrored under `rootfs/etc/portage` and is excluded from chezmoi deployment.

Restore it on a Gentoo machine with:

```sh
sudo rsync -a rootfs/etc/portage/ /etc/portage/
```

The `gnupg` keyring and password files are intentionally not tracked.
