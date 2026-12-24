# pq-doctor-bin (AUR)

Arch User Repository package for [pq-doctor](https://github.com/fakiolinho/pq-doctor).

`PKGBUILD` installs the static release binary for x86_64 and aarch64, plus the
license, docs, shell completions and man page. The package was built and
verified in an Arch Linux container for 0.24.0; the version and checksums
are updated for 0.54.0.

## Submit to AUR

Requires an AUR account and SSH key:

```bash
git clone ssh://aur@aur.archlinux.org/pq-doctor-bin.git
cp PKGBUILD .SRCINFO pq-doctor-bin/
cd pq-doctor-bin
git add PKGBUILD .SRCINFO
git commit -m "Initial import of pq-doctor-bin 0.54.0"
git push
```

## Checksums

The source checksums match the release's `SHA256SUMS`.
