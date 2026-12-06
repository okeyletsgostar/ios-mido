# mido (Redmi Note 4, MSM8953) — hardware facts and port deltas

Source: live device tree and sysfs from OrangeFox recovery on the test device.
Everything here is measured; anything unmeasured is marked **UNVERIFIED**.

## Identity / SoC
- `product` = `mido`, variant `QRD eMMC`, `secure:yes`, `Device unlocked: true`, critical unlocked: true.
- SoC MSM8953 (Snapdragon 625), model `Qualcomm Technologies, Inc. MSM8953 + PMI8950 QRD SKU3`.
- `compatible`: `qcom,msm8953-qrd-sku3` / `qcom,msm8953-qrd` / `qcom,msm8953` / `qcom,qrd`.
- 8x Cortex-A53, GICv2 `interrupt-controller@b000000` (GICD `0x0b000000`, GICC `0x0b002000`).
- RAM: 3 GiB (`MemTotal 2892736 kB`), same as iPhone X (D22AP). eMMC SDHCI `0x7824900`.
- GPU Adreno 506 (`a506_zap`, kgsl `0x1c00000`, iommu `0x1c40000`).

## Memory map (live DT)
```
memory reg = <0x0 0x40000000 0x0 0x40000000  0x0 0x80000000 0x0 0x80000000>
             bank0: 0x40000000..0x7fffffff (1 GiB)   bank1: 0x80000000..0xffffffff (2 GiB)
reserved:
  other_ext_region@0  0x84a00000 + 0x1e00000
  modem_region        0x86c00000 + 0x6a00000
  adsp_fw            0x8d600000 + 0x1100000
  wcnss_fw           0x8e7...   (top of venus window)
  venus / gpu alloc  0x80000000 .. 0x90000000
  splash             0x90001000 + 0x13ff000
  pstore             0x9ff00000
```
- Kernel RAM chosen: **0x48000000..0x7fffffff (896 MiB)**. LK loads the boot image at the bottom of
  bank0 (measured below), so XNU starts above the ramdisk. Ends at 0x80000000 (early FB L1 slot).
- LK load addresses on mido (**VERIFIED** by the fakexnu probe):
  loader image `0x40000000`, dtb `0x43400000`, ramdisk `0x43600000` (payload lives at 0x43600000).

## Display
- Panel `qcom,mdss_dsi_nt35596_tianma_fhd_video`, single DSI, **1080x1920**, video mode.
- Android fb0: `mdssfb_80000`, virtual 1080x3840, stride 4352, bpp 32 (Android path, NOT the LK splash path).
- LK splash buffer assumed identical to vince: **0x90001000**, packed 24 bpp, stride 3240.
  - 1080*1920*3 = **0x5eec00** bytes, ends 0x905efc00, inside the splash reservation (ends 0x91400000). **OK**.
- Framebuffer bpp/stride of the actual LK buffer on mido: **UNVERIFIED** (assumed 24 bpp packed like vince;
  the 32 bpp/4352 above is the Android framebuffer, which the loader does not use).

## Touch / input
- FocalTech **ft5435** at I2C-3 (`78b7000.i2c`), address **0x38**, input name `ft5435_ts`, fw `10.0.0`.
- Vince uses FocalTech too; base already carries `touch_focaltech()` (0060) and FT5xxx patches (0083/0086/0089/0090/0950).
- Exact interrupt GPIO for mido: **UNVERIFIED** (read from mido.dts touch node before relying on it).

## Same as vince (reuse unchanged)
- GICv2 bases, virtual timer INTID 20, timebase 19200000.
- eMMC SDHCI `0x7824900` (`0965-vince-emmc-root.patch`).
- Adreno 506 / GPU carveout layout (recheck pool base against the 1 GiB bank0, see below).

## Memory delta vs vince (kernel side, TODO)
vince assumed `PHYS_BASE 0x20000000, MEM_SIZE 0x60000000` (1.5 GiB) and optional 2nd bank at 0xa0000000.
mido: `PHYS_BASE 0x40000000, MEM_SIZE 0x40000000` (1 GiB). Patches to update:
- `0962-vince-fb24-early-console.patch` (FB phys/geometry, 2160 -> 1920)
- `0968-vince-display-fb24.patch` (VINCE_FB geometry)
- `0061-sweet-iphone-x-display-size.patch` (native panel 1080x2400 -> 1080x1920; keep logical 1125x2436 iPhone X)
- `0983-vince-gpu-carveout.patch`, `0987-vince-gpu-pool.patch`, `0995-vince-ram-second-bank.patch`,
  `1019-vince-pool-size-boot-arg.patch` (pool/ring must sit at the top of bank0 = 0x80000000, and the
  second bank is 0xa0000000..0xffffffff as on vince — recheck).
- `0960-vince-build-flag.patch` (build target mido)

## Porting decision (phase 1)
- Keep the proven **iPhone X (D22AP, iPhone10,3) iOS 16.7 userland** from the vince base. mido is 3 GiB like
  iPhone X. Display is scaled 1125x2436 -> 1080x1920 by MDP (aspect differs; accepted for bring-up).
- If the aspect/letterbox is a problem later, switch to **iPhone 8 Plus (D21AP, iPhone10,2)**: native
  1080x1920 and 3 GiB — a perfect physical match — but requires a different IPSW/ADT and userland retune.

## Probe log
- 2026-12-06: built mido device layer (mkadt_mido.py, loader.c, fake_main.c, mido_pack.py, rebuilt loader.Image).
- Probe #1 (`/tmp/mido-fake.img`): loader ran, printed `img=0x40000000 dtb=0x43400000 ramdisk=0x43600000`,
  then correctly refused: `!! ramdisk overlaps kernel memory` (our PHYS_BASE was still 0x40000000). Phone untouched.
- Fix: PHYS_BASE 0x48000000, MEM_SIZE 0x38000000; rebuilt loader + ADT, repacked.
- Probe #2 (`/tmp/mido-fake2.img`): **LOADER TEST PASSED** (green). Measured on screen:
  `physBase 0x48000000 mem 0x38000000`, `topOfKernelData 0x4901C800`, `boot_args 0x49010000 rev 2/2`,
  `ADT 0x49014000 props 09 kids 06`, `copied data ok`, `zero-filled tail ok`, `first prop: name`.
  => LK→loader→payload→ADT→framebuffer (24bpp packed @0x90001000, stride 3240) all work on mido.
