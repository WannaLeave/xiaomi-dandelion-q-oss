# Building the Xiaomi Dandelion kernel

This tree is a Linux 4.9.190 MediaTek kernel for the MT6765 platform. The
instructions below describe a standalone Kbuild invocation; they do not
produce a flashable boot image or replace the device-specific packaging step.

## Host requirements

Use a Linux x86_64 build host with the usual kernel build dependencies
(`make`, GCC/G++, binutils, flex, bison, bc, perl, openssl development
headers, and Python 2). The MediaTek DCT generator in `tools/dct` uses
Python 2 syntax and is invoked by `scripts/drvgen/drvgen.mk` through the
lower-case make variable `python`. Set both `PYTHON` and `python` when
building so the generator is called with the intended interpreter.

The Android integration in `kenv.mk` names these toolchains:

- GCC: `aarch64-linux-android-4.9`
- Optional Clang: `clang-r353983c`, with the GCC 4.9 AArch64 toolchain
  still available for the supporting binutils/sysroot setup.

The repository does not contain those prebuilts. Supply a trusted, compatible
toolchain separately; do not assume a random toolchain is ABI-compatible.

## Configure

From the repository root, set the paths to the toolchain binaries. The
cross-compiler prefix must end in a hyphen:

```sh
export CROSS_COMPILE=/absolute/path/to/aarch64-linux-android-
export PYTHON=python2
export python=python2

make O="$PWD/out" ARCH=arm64 CROSS_COMPILE="$CROSS_COMPILE" \
     PYTHON="$PYTHON" python="$python" dandelion_defconfig
```

After configuration, verify the resolved module settings before building:

```sh
grep -E '^(CONFIG_MODULES|CONFIG_MODVERSIONS|CONFIG_MODULE_SIG|CONFIG_LOCALVERSION)=' out/.config
```

`CONFIG_MODULES=y` must be present for separately supplied vendor `.ko`
files to be loadable. This only enables the module loader; it does not
provide the missing MediaTek vendor driver sources or package modules into
the Android image. Keep `CONFIG_MODVERSIONS` and module-signing policy
aligned with the actual target vendor modules rather than enabling them
speculatively.

## Build

```sh
make O="$PWD/out" ARCH=arm64 CROSS_COMPILE="$CROSS_COMPILE" \
     PYTHON="$PYTHON" python="$python" -j"$(nproc)" Image.gz-dtb dtbs
```

The `Image.gz-dtb` target appends the configured main DTB
(`mediatek/mt6765`) to `Image.gz`. In this tree,
`arch/arm64/Makefile` declares `Image-dtb Image.gz-dtb` as depending on
`vmlinux`, `scripts`, and the top-level `dtbs` target. That dependency
runs the MediaTek DTB preparation/check path and generates the DTB image
configuration files. It still does not create the final Android `dtbo.img`.
The Dandelion project DTS (`mediatek/dandelion`) is used as the project
overlay input in that path.
The generated device-tree include
`arch/arm64/boot/dts/dandelion/cust.dtsi` is not a checked-in source file. It
is generated from `drivers/misc/mediatek/dws/mt6765/dandelion.dws` by the DCT
generator during the DTB build.

## Android integration and packaging boundary

The root `Android.mk` is the Android build entry point and includes
`kenv.mk`. It configures the kernel and invokes Kbuild for
`KERNEL_ZIMAGE_OUT`. That invocation does not name a specific Kbuild target,
so the kernel tree's default `all` target applies; the ARM64 makefile wires
that default build to the configured kernel image and DTB build targets.

The Android makefile then creates `KERNEL_ZIMAGE_OUT.bin` as
`BUILT_KERNEL_TARGET`. When `MTK_HEADER_SUPPORT=yes`, it runs the Android
host `mkimage` tool with the `KERNEL` header and load address
`0xffffffff`; otherwise it copies the kernel output unchanged. The installed
kernel is copied to `$(PRODUCT_OUT)/kernel`.

The same makefile declares `BUILT_DTB_OVERLAY_TARGET` as dependent on the
kernel image, and `kenv.mk` names its expected path as
`arch/arm64/boot/dts/dtbo.img`. In this repository's visible makefiles,
MediaTek's `dtbs` preparation generates `dtboimg.cfg` and
`dtbimg.cfg`, while `dtbo_check` validates overlay application. There is
no in-tree recipe here that invokes `mkdtimg` or writes that `dtbo.img`;
the final overlay-image rule must come from the surrounding Android/vendor
build integration. If `BOARD_PREBUILT_DTBIMAGE_DIR` is set, this tree's
`Android.mk` also copies the built `mtk.dtb` to that directory as
`mtk_dtb`.

## Validation and safety

A successful Kbuild invocation is only a compile result. The standalone
`Image.gz-dtb` target (including its `dtbs` dependency) does not create a
complete Android `boot.img`, and the `dtbs` target does not by itself create
the final project `dtbo.img`. The Android integration in `kenv.mk` expects additional packaging
outputs (including the `.bin` kernel target and DTBO image) from the wider
vendor build system. Before flashing, verify the output image format, main
DTB and project overlay packaging, boot image header, ramdisk compatibility,
and recovery path for the exact MIUI 12.0.10.QCRMIXM Android 10 device. No
overclock or thermal-limit change is implied by these instructions. Keep a
known-good boot image available.

Build output is written to the separate `out/` directory; it is not committed.
