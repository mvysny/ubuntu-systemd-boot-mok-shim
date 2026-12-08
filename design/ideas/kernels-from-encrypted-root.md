# Sign only kernel images the encrypted root vouches for

**Status**: investigation, opened 2026-12-08. Nothing decided.

**Problem**: `rebuild-ukis` hands every `/boot/vmlinuz-*` to `kernel-install add`, and the
`zz-systemd-boot` hook does the same on a kernel install. Where `/boot` is an unencrypted
partition (Ubuntu's installer makes one beside a LUKS root), an attacker with brief access can
swap that image, and the next rebuild signs it into a UKI with the MOK: the installed chain
*altered*, breaking the promise `D_evil_maid_scope` keeps. The Fedora port closed this with its
`kernels_from_modules` decision (its kernel RPM also ships `/usr/lib/modules/<ver>/vmlinuz`).

**Found 2026-12-08** (`linux-image-7.0.0-48-generic` 7.0.0-48.48, `dpkg -c` / `dpkg-deb -e`):
the package ships the image **only** at `/boot/vmlinuz-<ver>`, mode 0600. No copy under
`/usr/lib/modules/`, so the Fedora fix does not port as is. Its `md5sums` lists
`boot/vmlinuz-<ver>`, and dpkg keeps that file under `/var/lib/dpkg/info/` on the encrypted root.

## Directions to weigh

- **Check the image against dpkg's record before signing**: `dpkg --verify linux-image-<ver>`, or
  compare md5 with `/var/lib/dpkg/info/linux-image-<ver>.md5sums`. Binds the exact packaged
  bytes, so a downgrade to an older signed kernel fails too. md5 only — is a second preimage
  against a fixed file a real threat?
- **`sbverify` the image against Canonical's certificate.** Catches a forged image, not a swap
  for an older, vulnerable Canonical-signed one.
- **Where the check runs**: `rebuild-ukis` alone, or a kernel-install plugin ahead of
  `60-ukify.install` so the dpkg-driven path is covered as well.
- **Does `/boot` even need to be a separate partition** on the setups this project targets? See
  `migrate-boot-off-btrfs.md`.

## Open questions

- `Q_initrd_inputs`: does anything else the UKI build reads come from `/boot` (microcode,
  `config-<ver>`, `System.map`)?
- `Q_hook_path`: does the `zz-systemd-boot` hook pass `/boot/vmlinuz-<ver>` to
  `kernel-install`, and does the check hold there, inside apt?
- `Q_verify_check`: should `verify` flag a `/boot/vmlinuz-*` that no longer matches dpkg's hash?
