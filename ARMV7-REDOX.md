# Redox ARMv7 and UEFI porting notes

This repository provides crates for implementing UEFI applications and
drivers. Its ARM32 work should be tracked separately from the initial Redox
Orange Pi One bring-up.

## Keep the boot paths separate

The initial Orange Pi One target is the Allwinner H3 / Cortex-A7. Its current
bring-up plan uses the board's Sunxi SD-card boot flow. UEFI should therefore
not be treated as a prerequisite for booting this board unless the selected
firmware and boot design explicitly introduce a UEFI stage.

AArch32 UEFI support remains a separate platform capability from AArch64 UEFI
support. A crate compiling on x86_64 or AArch64 does not demonstrate that
32-bit ARM UEFI applications can be built or executed.

## ARM32 validation checklist

- Confirm the intended ARM32 UEFI target and its ABI/calling-convention
  requirements before enabling it.
- Review pointer width, alignment, memory descriptors, protocol interfaces,
  and architecture-specific bindings.
- Build the UEFI crates for the selected 32-bit ARM target and verify the
  produced PE/COFF image format and machine type.
- Test only on firmware that actually exposes the corresponding ARM32 UEFI
  environment.

## Status

**ARM32 UEFI support is not established by this note.** The UEFI crate work is
optional for the initial non-UEFI Sunxi/H3 boot path and must not be confused
with the Redox ARMv7 kernel or userspace port.
