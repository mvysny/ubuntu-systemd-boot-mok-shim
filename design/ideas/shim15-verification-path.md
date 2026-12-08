# Correct `R_shim_security2`: how a UKI is actually verified under Ubuntu's shim 15.8

**Status**: investigation, opened 2026-12-08. Nothing decided.

**Problem**: `R_shim_security2` says shim 15.x overrides the firmware's Security2 protocol, and
that this is how a MOK-signed UKI passes `LoadImage()`. Ubuntu 26.04's own sources (shim
`1.59+15.8-0ubuntu2`, systemd 259.9, read 2026-12-08) say otherwise:

- shim installs its Security2 hook only under `#if defined(OVERRIDE_SECURITY_POLICY)`
  (`shim.c`), and Ubuntu's `debian/rules` never sets it.
- systemd-boot's `shim_load_image()` (`src/boot/shim.c`) installs **its own** security
  override, calling shim's `SHIM_LOCK` verify, when shim is older than 16.
- systemd-stub loading the kernel inside a UKI (`src/boot/linux.c`) installs an override whose
  `validate_payload()` accepts the embedded kernel without asking shim at all.

The conclusion (MOK-signed UKIs boot) stands; the mechanism the entry describes is wrong, and
`R_shim_trust_sources` already leans on the corrected one.

## To do

- Rewrite `R_shim_security2` against the 26.04 sources, with the provenance it now lacks.
- `Q_hardware`: confirm on a real boot, e.g. a UKI signed by an unenrolled key is refused at
  systemd-boot, with shim 15.8's verbose log (`SHIM_VERBOSE`).
- `Q_shim16`: what changes when Ubuntu moves to shim 16 (`SHIM_IMAGE_LOADER`, `MokListX` reaching
  the embedded kernel; see `Q_mokx_uki` in `replacement-chain.md`).
