# Dandelion performance and DVFS notes

Target profile: Xiaomi Dandelion / MT6765, MIUI 12.0.10.QCRMIXM
(Android 10), 3 GB RAM.

These notes describe source-level behavior. They are not a substitute for
measurements on the actual handset, and they do not claim that a kernel has
been built or tested on hardware.

## CPU governor defaults

The interactive governor defaults in this branch are:

- `go_hispeed_load = 95`
- `target_load = 85`
- Sampling rate remains 20 ms.

These values make the governor more willing to ramp toward hispeed under load.
Actual behavior still depends on the platform cpufreq driver, available OPPs,
thermal limits, and any userspace policy applied by the ROM.

## GPU OPP selection is silicon-dependent

The MT6765 GPU driver reads device information index 30 and selects an OPP
table based on the efuse value. The source maps values to different segments:

- `0x8` or `0xf`: MT6762M, 376 MHz top OPP.
- `0x1`, `0x7`, or `0x9`: MT6762, 650 MHz top OPP.
- `0x2` or `0x5`: MT6765T, 730 MHz top OPP.
- `0x20`: MT6762D, 600 MHz top OPP.
- Other values: default MT6765 segment, 680 MHz top OPP.

Do not force the MT6765T 730 MHz table onto every device. The driver chooses
the table for a reason: the silicon speed bin and its voltage/frequency
characteristics differ. The top OPP voltage and SRAM voltage are part of the
table and must not be guessed or copied independently.

## Thermal and power limits

The GPU DVFS path explicitly checks the maximum limited OPP and clamps a
requested frequency when thermal, power, or PBM limits apply. The driver also
registers its GPU power table with the thermal framework when
`CONFIG_THERMAL` is enabled. Preserve these protections; do not bypass the
thermal limit index or hold a high OPP for sustained workloads.

## Memory policy

The device defconfig enables ZRAM, ZSMALLOC, MediaTek low-memory hints,
MediaTek memory configuration, and Android Low Memory Killer. ZRAM's source
default compressor is LZO. Keep this baseline until runtime measurements show
a repeatable improvement from another policy; changing the compressor or
memory-killer behavior without device testing can trade responsiveness for
memory pressure or battery life.

## Validation still required

Before considering additional CPU/GPU frequency changes:

1. Read the actual device efuse/segment and runtime CPU/GPU OPP tables.
2. Confirm voltage tables and thermal trip/limit behavior on the handset.
3. Run sustained CPU, GPU, and mixed-load tests while logging temperatures,
   throttling, stability, and battery draw.
4. Compare against the unmodified kernel and retain a known-good boot image.

No CPU or GPU overclock is enabled by these branch changes. Thermal protection
and the silicon-specific DVFS tables remain intact.

## CPU OPP tables are also efuse-selected

The CPU DVFS platform reads efuse index 30 (and a low-yield bit from
efuse index 132) in `_mt_cpufreq_get_cpu_level()`. That level selects one
of several voltage/frequency tables; it is not safe to replace every unit's
table with the highest-bin table.

The source maps the CPU levels to these table families:

- Level 0: FY
- Level 1: SB
- Level 2: C65T
- Level 3: C65
- Level 4: C62
- Level 5: C62LY
- Level 6: C65R
- Level 7: C62D
- Level 8: C62DLY

The highest little-cluster OPP in those source tables ranges from 1.801 GHz
to 2.501 GHz, depending on the selected family. For example, C65T/SB tables
reach 2.501 GHz, C65 reaches 2.301 GHz, C62 reaches 2.001 GHz, and C62D
reaches 1.801 GHz. These are existing silicon-bin-specific OPPs, not a
recommendation to force a higher limit.

The platform code also initializes the CPU DVFS level from efuse at runtime
and installs the corresponding OPP table into the cpufreq policy. Keep that
selection logic and the matching voltage tables intact. The actual efuse
values and active OPPs on the user's handset have not been read, so no
device-specific CPU overclock can be justified from repository source alone.
