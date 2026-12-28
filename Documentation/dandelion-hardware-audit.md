# Dandelion hardware-driver build audit

Target context: Xiaomi Dandelion / MT6765, MIUI 12.0.10.QCRMIXM
(Android 10). This is a source/build-graph audit only; it does not prove
runtime operation or successful compilation.

## Device-tree wiring

The project DTS `arch/arm64/boot/dts/mediatek/dandelion.dts` includes
`custom_common.dtsi`, `touchscreen.dtsi`, and the generated
`<dandelion/cust.dtsi>`. The latter is generated from the project's DWS
input during the MediaTek drvgen path; do not hand-edit a generated output.

The touchscreen overlay enables the SPI3 touch node and declares FocalTech,
Novatek, and Himax compatible strings. It specifies a 720x1600 display
coordinate range, reset/interrupt GPIOs, and a 10-touch maximum. The same
DTS also enables a Goodix fingerprint node on SPI0. These details are
hardware wiring, not safe tuning knobs.

## Driver build graph checked

- Touchscreen: `CONFIG_TOUCHSCREEN_MTK` selects the MediaTek touchscreen
  directory; the directory Makefile includes the common framework and
  conditionally builds Himax, FTS/FT8006S, and Novatek NT36xxx SPI drivers.
  The device defconfig enables the corresponding Himax, FTS, and NT36xxx
  options.
- Camera: the defconfig enables MediaTek image sensor and calibration
  support; `drivers/misc/mediatek/Makefile` routes these options to the
  in-tree `imgsensor/src/` and `cam_cal/src/` directories.
- Sensors: the defconfig enables the MediaTek sensor framework and sensor
  hub options. The top-level MediaTek Makefile includes the sensors-1.0
  directory when the sensor framework option is enabled.
- Charging and fuel gauge: the defconfig enables the MTK charger and
  battery gauge options; the MediaTek charger and battery Makefiles provide
  the corresponding build paths.
- Thermal and DVFS: `CONFIG_THERMAL`, `CONFIG_CPU_THERMAL`, MediaTek
  thermal, CPU frequency, PTPOD, and GPU DVFS options are enabled. The
  MediaTek top-level Makefile includes its thermal subtree, while the MT6765
  power Makefile selects the MT6765 GPU-frequency and CPU power-management
  sources.

## Connectivity caveat

The in-tree connectivity Makefile always builds the connectivity/WMT
adaptation objects. The actual WLAN/WMT implementation is conditionally
pulled from sibling Android vendor directories when
`CONFIG_WLAN_DRV_BUILD_IN=y`; those expected paths are under
`../vendor/mediatek/kernel_modules/connectivity/`. The checked
`dandelion_defconfig` enables `CONFIG_MTK_COMBO_WIFI=y` but does not set
`CONFIG_WLAN_DRV_BUILD_IN`. Thus the combo-Wi-Fi platform option alone does
not cause the separate vendor WLAN implementation to be compiled into this
kernel. Confirm whether the Android 10 vendor build supplies that option or
ships matching WLAN/WMT modules, and verify their ABI before packaging.

## Build and tuning guardrails

- Keep the Dandelion DTS, generated DCT output, touchscreen GPIOs, camera
  sensor selection, charger limits, and thermal tables unchanged unless a
  concrete device-specific mismatch is demonstrated.
- Do not disable thermal, CPU cooling, GPU DVFS, or PMIC/charger protections
  to chase benchmark scores.
- Do not infer working hardware merely from a `CONFIG_*=y` line. Confirm
  the final `.config`, compiled objects/modules, Android vendor modules,
  boot logs, and actual device functions.
- A successful kernel image build is not equivalent to a complete Android
  boot image, DTBO package, or validated flashable release.

## Validation still outstanding

No full kernel build, Android packaging build, boot test, or physical
hardware test has been performed in this audit. Validate touchscreen
gestures and sleep/wake, camera front/rear paths, sensor readings, Wi-Fi
and Bluetooth, GPS, charging/current reporting, thermal throttling, and
suspend/resume on the handset before calling the kernel daily-driver ready.

## WLAN/WMT integration and module compatibility

The Dandelion defconfig selects `CONFIG_MTK_COMBO=y`, the MT6765
CONSYS chip, and the platform BT/GPS/Wi-Fi options. However, the connectivity
Makefile's built-in vendor-driver branch is guarded by the separate
`CONFIG_WLAN_DRV_BUILD_IN=y` condition. When enabled, it requires three
sibling source directories: vendor WMT common, WLAN character-device
adapter, and WLAN gen4m core. It creates symlinks into the kernel tree and
builds those sources with the in-tree connectivity adapters. The checked
defconfig does not explicitly enable that build-in switch.

The in-tree `connadp` objects provide platform/WMT bridge functions; they
are not the complete gen4m WLAN implementation. Do not set
`CONFIG_WLAN_DRV_BUILD_IN=y` blindly: first obtain the exact vendor source
revision expected by this Android 10 device tree and verify all three
required directories and their Kconfig/Makefile dependencies. A different
MT6765 device's external module repository is not sufficient evidence of
binary or source compatibility.

The defconfig sets `CONFIG_LOCALVERSION="-perf"` and enables automatic
local version suffixes. Preserve the release string and build configuration
expected by the installed vendor modules. Before using prebuilt modules,
compare `uname -r`/kernel release, architecture, compiler ABI, symbol
versions (if MODVERSIONS is enabled), exported symbols, module signatures,
and the module's declared dependencies. Never use forced module loading as
a compatibility workaround. No matching Android 10 vendor WLAN source or
module set has yet been verified in this audit.

## Immediate build gate

A standalone kernel compile can validate the in-tree kernel and connectivity
adapter objects, but it cannot validate Wi-Fi functionality if the external
WMT/WLAN sources are absent. Treat successful compilation as a partial build
only until the exact vendor connectivity sources or matching device modules
are identified and tested on the target ROM.

## Bluetooth, GPS, and FM source-availability audit

The Dandelion defconfig enables `CONFIG_MTK_COMBO_BT=y`,
`CONFIG_MTK_COMBO_GPS=y`, `CONFIG_MTK_GPS_SUPPORT=y`,
`CONFIG_MTK_GPS_EMI=y`, `CONFIG_MTK_FMRADIO=y`, and
`CONFIG_MTK_BTIF=y`. The connectivity Kconfig describes the combo BT,
combo GPS, GPS support/EMI, and FM options, but the checked repository tree
contains only the connectivity adapters under
`drivers/misc/mediatek/connectivity/`; it does not contain the expected
vendor WMT/BT, GPS, or FM implementation source directories. A selected
Kconfig symbol alone does not prove that the corresponding radio driver is
compiled or operational.

BTIF is different: `drivers/misc/mediatek/btif/Kconfig` defines
`MTK_BTIF`, the parent MediaTek Makefile includes `btif/` when enabled,
and `btif/Makefile` includes `common/`. Its in-tree implementation builds
`btif.o` from `mtk_btif.o`, `mtk_btif_exp.o`,
`btif_dma_plat.o`, and `btif_plat.o`. This confirms the low-level A/D-die
BTIF transport component is present, not the complete Bluetooth stack or
vendor combo firmware interface.

Do not add guessed BT/GPS/FM source trees or turn on a speculative
built-in-driver switch. Obtain the exact matching Android 10 vendor
connectivity sources and device firmware/NVRAM, then verify their build
integration against this 4.9.190 tree. Keep the existing radio-related
symbols unchanged until that source set is available; the current audit
establishes configuration intent and source gaps, not runtime functionality.

## Android kernel-module packaging audit

The Android integration in `Android.mk` builds the configured kernel image,
optionally wraps it with the MediaTek header tool, installs the kernel image,
and can copy the generated `mtk.dtb` to the prebuilt-DTB output. It declares
the DTBO output dependency, but this repository's rule does not itself show
a recipe that creates the final `dtbo.img`; the wider vendor build must
provide that packaging step.

`kenv.mk` contains helper macros for moving and cleaning kernel module
files, but the module output variables/dependencies are commented out in
the inspected integration. `Android.mk` has no active module build/install
target in the inspected rules. Therefore this kernel repository alone does
not demonstrate that vendor `.ko` files are built, copied into the Android
images, or kept in sync with the resulting kernel. Treat module installation
as an unresolved Android device-build responsibility, not as a completed
kernel-build output.

The checked Dandelion defconfig explicitly sets the local version to
`-perf` and enables automatic local-version suffixes. Preserve and verify
the final `kernel.release` against the installed vendor modules. The
defconfig inspection did not establish a complete, matching vendor module
set, and no module ABI check or device-side `modinfo`/load test has been
performed.

Do not transplant the publicly visible `rsuntk-oss/mtk_connectivity_module`
tree into this kernel: its own README says it targets kernel 4.19.x and is
not intended for 4.14 or older, while this source is 4.9.190. Likewise,
build instructions from other MT6765 device projects are evidence of the
general three-directory integration pattern only, not proof that their
vendor source revision, firmware, NVRAM, or module ABI matches Dandelion
Android 10.

Before calling packaging complete, the matching Android 10 vendor build
must provide and verify the exact WLAN/WMT implementation (or matching
prebuilt modules), its firmware/NVRAM, module dependencies and load order,
the final kernel release/ABI, and the final DTBO packaging rule. Do not
remove stock modules or force-load replacements as a workaround.


## Android module packaging and vendor firmware cross-reference

The checked `arch/arm64/configs/dandelion_defconfig` explicitly sets
`CONFIG_MODULE_SRCVERSION_ALL=y`, but does not explicitly set
`CONFIG_MODULES`, `CONFIG_MODVERSIONS`, or `CONFIG_MODULE_SIG`.
The Kconfig definitions make these separate controls: source-version
metadata is not the same as symbol versioning or signature enforcement.
Do not infer the final module policy from the defconfig alone; record
`CONFIG_MODULES`, `CONFIG_MODVERSIONS`, `CONFIG_MODULE_SIG`, and
`CONFIG_MODULE_SIG_FORCE` from the generated `.config` after
`olddefconfig`.

The Android integration files expose a packaging gap. `kenv.mk` defines
helpers for moving and cleaning module files, but `Android.mk` comments
out the `KERNEL_CONFIG_MODULES`, `KERNEL_MODULES_OUT`, and
`KERNEL_MODULES_DEPS` assignments. The visible Android.mk build graph
builds and installs the kernel image; it does not show a corresponding
`modules`/`modules_install` or vendor `.ko` staging recipe. Therefore,
do not assume a kernel build from this repository will also produce and
package the vendor modules needed by MIUI. If the final `.config`
contains modules, the Android/vendor build must explicitly install and
stage the exact module set under the expected vendor path, preserving
`kernel.release` and dependency metadata.

A public adjacent reference was inspected:
`Redmi-MT6765/vendor_xiaomi_dandelion`, branch `lineage-18.1`,
generated `dandelion-vendor.mk`. Its manifest lists platform firmware
assets such as Wi-Fi RAM code, WMT/BT firmware, GPS `MNL.bin`, and MT6631
FM patch/coefficients, plus WMT/WLAN userspace services and init files.
The manifest does not list kernel `.ko` files. This is useful as an
inventory clue only: it is a different Android/vendor tree, not proof that
these binaries, firmware names, or service files match the target
MIUI 12.0.10.QCRMIXM installation. Do not copy or substitute them without
checking the exact device/ROM build fingerprint, firmware revisions,
device-tree expectations, and driver ABI.

## Next validation gate

On the target phone/ROM, capture the active kernel release and module
state (`uname -r`, `cat /proc/modules`, and the relevant
`/vendor/lib/modules` or `/vendor/lib/modules/*` inventory, if present).
Also capture the running ROM build fingerprint and the Wi-Fi/BT/GPS
firmware file names. Compare these against the generated kernel
`.config` and vendor init scripts before changing connectivity build
options. Do not remove vendor modules or force-load alternatives as a
diagnostic shortcut; first identify whether each driver is built-in,
loaded as a module, or supplied by a vendor service.

## Firmware and vendor-tree inventory

The repository root has no top-level `vendor/` directory. The in-tree
`firmware/` directory is the generic Linux firmware collection (with
upstream device-family folders and firmware documentation); its checked
top-level inventory contains no MediaTek/MT6631/WMT/GPS platform firmware
directory. The connectivity subtree itself contains only
`Kconfig`, `Makefile`, and the four adapter source/header files under
`common/`. This confirms that the matching platform radio firmware and
vendor implementation are not supplied by this kernel repository.

Do not mistake the generic `firmware/` directory for the Dandelion vendor
firmware package. In particular, do not add firmware filenames guessed
from another MT6765 ROM or copy files from an Android 11 dump into the
Android 10 target. The exact firmware/NVRAM names and revisions must come
from the installed MIUI 12.0.10.QCRMIXM vendor image or a verified matching
Android 10 vendor source tree.

The checked Android integration also does not create a vendor module
package from this repository alone: the module staging variables in
`kenv.mk` are commented out, and the visible `Android.mk` rules build
and install the kernel image rather than running `modules_install`.
Before changing the connectivity configuration, inventory the target
phone's existing `/vendor/lib/modules` and vendor firmware directories,
then compare each driver/module's release, dependencies, and ABI with the
new kernel's generated `.config` and `kernel.release`.

## Android 10 Dandelion dump cross-reference (inventory only)

A separate public dump, `redmi-mt6765-dev/alps_dandelion_dump`, identifies
itself as Dandelion/MT6765, Android 10, kernel 4.9.190, but its build
fingerprint is an ALPS engineering/test-keys image
(`full_k62v1_64_bsp-eng`, `QP1A.190711.020`), not the target Xiaomi
MIUI 12.0.10.QCRMIXM release. Its vendor partition lists candidate radio
modules named `bt_drv.ko`, `fmradio_drv.ko`, `gps_drv.ko`,
`wlan_drv_gen4m.ko`, `wmt_chrdev_wifi.ko`, and `wmt_drv.ko`.
Its firmware inventory includes `MNL.bin`, `WIFI_RAM_CODE_soc1_0_1_1.bin`,
`WMT_SOC.cfg`, `BT_FW.cfg`, `fm_cust.cfg`,
`mt6631_fm_v1_coeff.bin`, `mt6631_fm_v1_patch.bin`, and
`soc1_0_*` patch/RAM images.

This cross-reference is useful only as a checklist of names to compare
against the handset. It is not proof that the modules, firmware, NVRAM,
userspace services, or ABI match Xiaomi's MIUI build. Do not copy these
files into the kernel tree or replace the MIUI vendor partition with this
engineering dump. Obtain the target phone's own inventory and compare
actual file hashes, module metadata, kernel release, and service/init
configuration before making any integration change.

## Loadable-module support and packaging gap

The original `dandelion_defconfig` did not set `CONFIG_MODULES=y`.
In this kernel's `init/Kconfig`, `MODULES` has no enabling default, so
omitting the symbol leaves loadable-module support disabled in a normal
defconfig resolution. This is incompatible with a vendor image that
expects external `.ko` drivers. The defconfig now explicitly enables
`CONFIG_MODULES=y` so the kernel can load separately supplied vendor
modules.

This change only enables the module loader; it does not build or package
the missing MediaTek connectivity modules. The current defconfig does not
explicitly enable `CONFIG_MODVERSIONS` or `CONFIG_MODULE_SIG`. Do not
turn either on speculatively: first inspect the actual MIUI vendor modules
and stock kernel configuration, then compare their vermagic, symbol
dependencies, compiler/build details, and signing policy with a complete
build of this kernel.

The Android integration's module staging variables remain commented out
in `kenv.mk`, and the visible `Android.mk` recipe does not run
`modules_install`. A later packaging change must therefore be based on
the real target vendor module layout and the Android build's expected
install paths, not on an assumed generic `/lib/modules` destination.

## Touch-panel driver selection audit

The Dandelion project DTS includes one SPI3 node at `touch@0` whose
compatible list contains all three strings:

- `focaltech,fts`
- `novatek,NVT-ts-spi`
- `mediatek,himax_touch`

The same node's comments identify the documented panel as Focaltech
FT8006S and also carry Novatek NT36525B-specific settings. The source tree
contains matching driver implementations: Focaltech FT8006S SPI,
Novatek NT36xxx SPI, and Himax HX83102. Their OF match tables include the
corresponding compatible strings. The Dandelion defconfig currently enables
all three driver families, including the Himax HX83102 IC implementation.

This looks like a multi-panel compatibility arrangement rather than proof
that all three controllers are present simultaneously. Do not remove two
drivers or rewrite the compatible list based only on DTS comments: first
identify the actual touch controller and firmware on the target
MIUI 12.0.10.QCRMIXM device. Keep the reset/IRQ GPIO definitions and SPI
frequency unchanged until that identification and a real touch test are
available. A successful kernel compile would not prove the correct driver
bound or that touch, suspend/resume, gestures, and firmware update work.

## Android vendor module-load sequence reference (non-MIUI dump)

The public Android 10 Dandelion/MT6765 engineering dump previously inventoried
contains vendor init rules that illustrate how the external connectivity
modules are consumed:

- `init.wmt_drv.rc` inserts `/vendor/lib/modules/wmt_drv.ko` on boot.
- After `vendor.connsys.driver.ready=yes`, separate rules insert
  `bt_drv.ko`, `wmt_chrdev_wifi.ko`, the selected
  `wlan_drv_${ro.vendor.wlan.gen}.ko`, `gps_drv.ko`, and
  `fmradio_drv.ko`.
- `init_connectivity.rc` starts `wmt_loader` and `wmt_launcher`; the
  readiness property is part of the vendor-side sequencing.

This confirms that, in that dump, enabling kernel module support is only
one prerequisite: the vendor partition also supplies the module binaries,
firmware, init rules, and readiness coordination. It does not establish
that the same files, property names, module order, or module ABI are used
by MIUI 12.0.10.QCRMIXM. Treat this as an architecture reference only;
do not copy these init files or binaries into the target ROM.

For the target MIUI build, preserve its own vendor init scripts and module
set. Before claiming connectivity compatibility, compare the target
modules' vermagic and required symbols against the exact built kernel,
then validate WMT readiness and each radio service on the device. Do not
force-load a module to bypass a mismatch.

## Camera, audio, and sensor build-graph audit

### Camera sensor selection

The Dandelion defconfig sets `CONFIG_MTK_IMGSENSOR=y`,
`CONFIG_MTK_CAM_CAL=y`, and a twelve-entry
`CONFIG_CUSTOM_KERNEL_IMGSENSOR` list:

- Hynix HI1337 variants I, II, and III
- GalaxyCore GC5035 variants I, II, and III
- Hynix HI259 variants I, II, and III
- OmniVision OV02B variants I and III
- GalaxyCore GC02M1 variant II

The MT6765 image-sensor Makefile iterates that list and checks for a
Dandelion project-specific implementation first, then a platform
implementation, and finally falls back to the common v1 driver directory.
All twelve named driver directories and their sensor source/header files
are present under `drivers/misc/mediatek/imgsensor/src/common/v1/`.
The common sensor list registers each selected driver under its matching
compile-time define, and the MT6765 camera hardware table contains the
camera clock, regulator, GPIO, I2C and power-sequence plumbing.

This confirms that the twelve configured sensor variants have source
coverage in this repository and are wired into the image-sensor build
selection. It does not establish which physical sensor module is installed
on the target handset or which one the MIUI camera HAL expects. Do not
prune the list or alter power sequences based on naming alone; identify
the exact front/rear module variants from the target MIUI vendor camera
configuration before changing them.

### Sensor framework and hub

The defconfig enables `CONFIG_MTK_SENSOR_SUPPORT=y`,
`CONFIG_MTK_SENSORS_1_0=y`, `CONFIG_NANOHUB=y`,
`CONFIG_CUSTOM_KERNEL_SENSORHUB=y`, accelerometer, ALS/PS, barometer,
step-counter and multiple situation-hub options. The top-level sensor
Makefile includes the sensor hub and sensor class directories, while
the sensor-hub Makefile includes the SCP NanoHub and power-monitor
objects when NanoHub is enabled. The accelerometer, ALS/PS, barometer,
step-counter and situation Makefiles each route their hub-specific
objects through the corresponding config symbols.

One configuration point needs device confirmation: the defconfig has
`# CONFIG_CUSTOM_KERNEL_MAGNETOMETER is not set` while
`CONFIG_MTK_MAGHUB=y`. The magnetometer directory itself is selected by
`CONFIG_CUSTOM_KERNEL_MAGNETOMETER` in the parent sensor Makefile, so
the MAGHUB subdirectory option alone does not select that parent directory.
The current defconfig therefore appears not to build the magnetometer
class/hub path. This may be intentional if the target board has no
magnetometer or exposes it through another hub path. Do not enable it
blindly; compare the actual MIUI sensor HAL list and target sensor
inventory first. The configured hub options are not proof that every
sensor type is physically present.

### Audio path

The defconfig enables the ASoC core, MediaTek's new audio architecture,
the MT6357 codec selection, the MediaTek codec Bluetooth CVSD path,
and the SCP support. The sound Makefiles route the new architecture to
the MT6765 platform directory and include the MT6357 codec, vendor
glue, and common AFE components. The MT6765 audio IPI platform object
is present in-tree.

The audio IPI Makefile only selects the full platform/common IPI
implementation when the audio CM4 or audio DSP support conditions are
met; otherwise it builds a dummy IPI object to avoid build errors.
The inspected defconfig enables SCP but does not explicitly enable
the audio DSP or SCP smart-PA/VOW conditions that promote this branch
to the full audio IPI implementation. This does not by itself prove a
broken audio path: the primary AFE/codec path is selected separately,
and some audio functions may not require the audio IPI branch. It does
mean that audio DSP/offload features must not be assumed available from
the SCP symbol alone.

Keep the MT6357 codec selection and audio routing unchanged. Before
tuning audio or enabling DSP/offload options, verify the target MIUI
audio HAL, device-tree audio nodes, amplifier hardware, and matching
vendor firmware/configuration. A kernel config audit cannot validate
speaker, earpiece, microphone, headset, Bluetooth call audio, or
recording quality.

### Validation status

These checks are source/build-graph evidence only. No complete build,
generated `.config` review, audio playback/recording test, camera HAL
test, or sensor readout test has been performed. Validate all camera
modules, each sensor exposed by the target HAL, audio routes, suspend
and resume, and sensor-hub readiness on the actual MIUI
12.0.10.QCRMIXM handset before removing drivers or changing hardware
configuration.

## Thermal, battery, and charging build-path audit

The defconfig enables the generic thermal framework and CPU thermal
cooling, plus the MediaTek MT6765 thermal platform. The thermal Makefiles
include the MT6765 thermal-control object, PMIC efuse reader, and the
two MT6357 buck temperature-monitor objects. The generic MediaTek thermal
Makefile also includes the thermal monitor, shutdown cooler, backlight
and flashlight coolers, camera cooler, and platform-specific MT6765
thermal directory. This is the expected protection/control path for the
SoC and PMIC thermal zones; do not disable thermal or cooler objects to
improve benchmark scores.

The battery/charging configuration selects gauge version 30 and the
MediaTek charger framework. The version-30 power-supply Makefile includes
the battery gauge implementation and charger subtree. The charger
Makefile builds the charger class, MTK charger state machine, charger
type detection, adapter and PD interfaces, plus the selected BQ2560X
charger implementation. The defconfig also enables kernel power-off
charging and Pump Express Plus/2.0 support. The source tree contains the
corresponding BQ2560X driver and gauge-30 battery implementation.

The MT6765 GPU DVFS source explicitly maintains thermal-protection and
power-budget limiting state alongside battery protection and its
efuse-selected OPP table. Preserve these limits and the stock charger,
battery-gauge, PMIC, and thermal settings. Do not enable any
"unlimited charger" option, ignore thermal/PBM limits, force fixed GPU
frequency/voltage, or alter battery/charger current limits without
verified hardware specifications and sustained thermal/electrical tests.

This is a source/build-graph audit, not proof that the exact board's
charger IC, battery profile, thermal sensors, or vendor charging policy
matches the target MIUI image. The selected BQ2560X driver and MT6357
thermal-monitor sources should be checked against the handset's actual
hardware and MIUI vendor configuration before any changes. Validate
charging detection, current/voltage reporting, charging while powered
off, temperature throttling, low-battery behavior, and suspend/resume
on the target device.
