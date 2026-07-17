# OP-TEE QEMU RISC-V64 Patch Set

This repository carries optional patch series applied by `build/qemu_riscv64.mk`
before building selected upstream subprojects.

Directory layout:

- `u-boot/`: patches for upstream `u-boot/u-boot.git` `refs/tags/v2025.01-rc5`
- `linux/`: patches for upstream `torvalds/linux.git` `refs/tags/v6.19-rc2`
- `opensbi/`: patches for upstream `riscv-software-src/opensbi.git` `refs/tags/v1.8`

If a subdirectory is missing or contains no `*.patch` files, the build skips it.
