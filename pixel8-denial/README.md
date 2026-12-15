# pixel8-erofs: EROFS-enabled kernel for Pixel 8 (shiba) Denial Mobile

This branch is `00860bdedea46569f43602dd24fd1ca00ecb8e96` (tag `kernel-2026.11.24`,
the same source as the prebuilt `linux-omamobile 7.3.0rc6.r906.g00860bdedea4`)
plus one config fragment. No kernel source code is changed.

## Why

Droidloom (Denial Mobile's Android app support) mounts its Android system
images as EROFS. The prebuilt omamobile kernel for shiba has
`# CONFIG_EROFS_FS is not set`, so Droidloom fails with
`unknown filesystem type 'erofs'`.

## What changed

- `kernel/configs/pixel8-erofs.config`: enables EROFS built in, with xattrs,
  POSIX ACLs, security labels, file-backed mounts and compressed clusters
  (LZ4, LZMA, deflate, zstd). It also sets `LOCALVERSION="-omamobile-erofs"`
  and disables `LOCALVERSION_AUTO`, so the kernel release becomes
  `7.3.0-rc6-omamobile-erofs` and its modules live in their own directory.
  The old kernel's modules stay in place for rollback.

## How it was built

1. Start from the running phone's config (`/proc/config.gz`), not from
   defconfig, so every other option stays the same.
2. Merge `kernel/configs/pixel8-erofs.config` and run `olddefconfig`.
3. `make ARCH=arm64 LLVM=1 Image modules` with Debian clang 19.1.7.
   The prebuilt kernel was built with Android clang 22.0.2, so a few
   compiler-dependent options differ (`ARM64_LSUI` off, `ARM64_BTI_KERNEL` on).
4. Pack `Image` with `lz4 -l -9`, then build a v4 boot image with an empty
   command line and an AVB hash footer (AOSP test key), the same way
   omamobile builds `boot.img`. The boot command line comes from vendor_boot
   and bootconfig and is unchanged.

Resulting `boot-erofs.img` sha256:
`d7d5f8bb38a4e9d2bd052c6b1a4b6fc9bb0e2ed9134ba7f65472919ea1703ea3`

Boot images and modules are not stored in this repository.

## License

Same as the kernel: GPL-2.0. The added fragment and this note are
Copyright (C) 2026 Kai (UltraAI), GPL-2.0.
