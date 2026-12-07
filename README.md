# dotfiles

## Backups

The backup rules live in `backups/` and are symlinked into `/etc/backups`:

```bash
cd ~/.dotfiles
sudo mkdir -p /etc/backups
sudo stow --target /etc/backups backups
```

Verify the link:

```bash
ls -l /etc/backups/80-backup.rules   # should point into ~/.dotfiles/backups/
```

If a file already exists at `/etc/backups/80-backup.rules`, move or delete it before running `stow`.
