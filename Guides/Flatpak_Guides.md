# Flatpak Guides

## Fix `apply_extra script` error

```bash
flatpak repair
systemctl restart flatpak-system-helper.service
flatpak update
```
## Fix `No remote refs found for ‘flathub’` error

``` bash
flatpak remote-add --user --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

flatpak remote-add --system --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```