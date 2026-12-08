# Shutting out a replacement boot chain

**Status**: brainstorm, opened 2026-12-08 (GitHub issue #1). Nothing decided. The same
brainstorm lives in the Fedora sister repo, `design/ideas/replacement-chain.md` there; keep the
two in step.

**Problem**: whoever can write the ESP can swap the whole chain for a different, fully signed
one and show a fake passphrase prompt (`R_shim_trust_sources`, `D_evil_maid_scope`). A firmware
password and no removable-media boot make that take the disk out of the machine, which is still
minutes on a laptop with an M.2 slot. The three ways in:

1. Stock Ubuntu GRUB at `EFI/ubuntu/grubx64.efi`: it boots a Canonical-signed kernel with the
   initrd on `/boot`, or one the attacker put on the ESP beside an edited `EFI/ubuntu/grub.cfg`.
2. A Type 1 entry in our own systemd-boot: a Canonical-signed kernel with the attacker's initrd.
3. Another distribution's Microsoft-signed shim at `EFI/ubuntu/shimx64.efi`, with that
   distribution's GRUB and kernel.

## Directions to weigh

- **Firmware-owned keys, Microsoft's third-party CA left out of `db`.** The only
  verification-side fix for 3. Keep Windows' CA (dual boot) and Microsoft Option ROM UEFI CA
  2023, drop UEFI CA 2011/2023. Breaks **Never brick** where an option ROM, a GPU's above all,
  is signed only by the 2011 UEFI CA: a black screen with no way into setup. Could an opt-in
  mode check the machine's option ROMs first, from the TPM event log of a boot?
- **TPM attestation the user checks before typing the passphrase** (tpm2-totp, or a phrase
  sealed to PCR 7 + 4 that only the genuine chain can unseal and show). Detects all three
  ways in. Breaks **No TPM required** unless it is an optional layer; the passphrase
  stays the unlock and the TPM only proves the chain. Overlaps `tpm2-auto-unlock.md`.
- **`MokListX` with Canonical's CA plus `MokIgnoreDB`.** Closes 1 and 2, not 3; costs
  MokManager, the fallback, likely fwupd and Windows from the systemd-boot menu. Rejected as a
  default in `D_evil_maid_scope`; only worth it combined with one of the above.
- **Starve the stock GRUB path** — purge `grub-efi-amd64` so `/boot/grub/grub.cfg` and
  `/boot/initrd.img-*` stop being written. Makes 1 need the attacker's own config and initrd on
  the ESP: more files, not a closed door. Unchecked whether `shim-signed` lets GRUB go — its
  postinst may run GRUB's installer.
- **Tamper evidence after the fact.** `verify` could compare `shimx64.efi` and
  `EFI/ubuntu/grub.cfg` with `shim-signed`'s and GRUB's copies under `/usr/lib/` and flag a
  Type 1 entry (check 17 does). Tells the user after one boot, which is too late for the
  passphrase but says to change it.

## Open questions

- `Q_shim_compare`: which file under `/usr/lib/shim/` is byte-identical to the ESP's
  `shimx64.efi` on 26.04, so `verify` could compare them read-only?
- `Q_option_roms`: which laptops ship option ROMs signed only by the 2011 UEFI CA, and how would
  an opt-in mode know before it enrolls keys?
- `Q_mokx_uki`: under shim 15.8, systemd-stub accepts the kernel inside a UKI through its own
  security override without asking shim — so `MokListX` would not reach it. Does that hold on
  hardware?
