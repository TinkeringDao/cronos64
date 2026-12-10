# cronos64

Native `aarch64` (`GOARCH=arm64`) Go userspace runtime, ARMv8 NEON `int8` wake-word SIMD, appended FDT v17 device-tree patcher, userspace thermal supervisor, and local-only 60 Hz companion UI for unlocked Echo Show 5 (2nd Gen, `cronos` / `C76N8S`, MediaTek `MT8163V/B`).

<p>
  <a href="https://github.com/TinkeringDao/cronos64/actions/workflows/ci.yml"><img src="https://github.com/TinkeringDao/cronos64/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://github.com/TinkeringDao/cronos64/actions/workflows/security.yml"><img src="https://github.com/TinkeringDao/cronos64/actions/workflows/security.yml/badge.svg" alt="Security" /></a>
  <img src="https://img.shields.io/badge/Arch-aarch64_%2B_ARMv8_NEON-0D597F" alt="aarch64 + ARMv8 NEON" />
  <img src="https://img.shields.io/badge/Linux-Alpine_(No_Android)-34363E" alt="Alpine Linux" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="MIT License" /></a>
</p>

## Why This Fork Exists

[`HuskerMinion/techo5`](https://github.com/HuskerMinion/techo5) replaces Fire OS on `amonet`-unlocked Echo Show devices with Alpine Linux and a single Go daemon (`echod`). On `cronos` (`4x Cortex-A53`), upstream ships a 32-bit `armv7` userland because the stock `4.9.337-g8d928c5176cc` kernel's proprietary MediaTek camera ISP (`kd_camera_hw`) and `ION` allocator paths expect word-sized ioctl layouts — and rebuilding that kernel from source alters `struct device`, breaking symbol CRCs against the closed `mt76x8_wlan.ko` and `mt76x8_bt.ko` radio modules.

`cronos64` moves `echod` and the Alpine userland on `cronos` to native 64-bit (`aarch64`) **without rebuilding the kernel**, while locking network egress strictly to local LAN / overlay addresses:

- **LP64 Camera ISP & `ION` Ioctls (`echod/internal/hardware/camera/ioctl_layout_lp64.go`)** — Native 64-bit struct layouts pinned across syscalls with `runtime.Pinner`, preserving the 32-bit ILP32 layout when built with `GOARCH=arm`.
- **ARMv8 NEON Wake-Word Assembly (`echod/third_party/microwakeword/interpreter/dot_int8_arm64.s`)** — Hand-tuned `SMULL` / `SMLAL` / `ADDV` `int8` dot-product kernel accelerating quantized `microwakeword` inference on Cortex-A53.
- **Appended FDT Patching & Memory Recovery (`tools/linux/patch-dtb.py`)** — Patches all 11 appended board-revision device trees to reclaim unused `consys-reserve-memory` and `secure-carveout` regions and strip `amzn,mic-downmix` from `/soc/spi@1100a000/spi@0`, paired with `384 MiB` `lz4` ZRAM, `deadline` eMMC scheduling, and `interactive` cpufreq boot tuning (`tools/linux/rootfs/lib/techo5-unthrottle.sh`).
- **Stereo 2-Mic TDOA + `AEC3` Loopback (`echod/internal/hardware/mic/tdoa.go`)** — Computes raw `Ch0`/`Ch1` PDM time-difference-of-arrival azimuth ahead of mono downmix while preserving `Ch2`/`Ch3` speaker reference channels for WebRTC `AEC3` barge-in.
- **Userspace `mtktscpu` Thermal Loop (`echod/internal/hardware/thermal/`)** — Steps `/proc/cpufreq/cpufreq_limited_max_freq_by_user` down at `>= 80 °C` and back up below `75 °C` across `FY` silicon OPPs, clamping fail-safe to `1.05 GHz` if sysfs cannot be read.
- **60 Hz Companion Loop & Local Egress Guard** — Dirty-rectangle companion face (`echod/internal/feature/robot`, `display/robot_face.go`), `30 Hz` `OV02B10` Bayer luma gaze, `GT9xx` touch gestures, bounded `30 Hz` WebSocket actuator pose bridge ([`docs/reachy-bridge.md`](docs/reachy-bridge.md)), pre-flash TWRP backup verifier (`tools/verify-cronos-backup.py`), and `net.Dialer.Control` post-DNS filtering (`echod/internal/lib/netguard/localonly.go`) restricting connections to RFC 1918, RFC 6598, and IPv6 ULA ranges.

## Build & Test

```sh
# Run Go unit tests and build static arm64 daemon
cd echod
go test ./...
GOOS=linux GOARCH=arm64 CGO_ENABLED=0 go build -trimpath -ldflags '-s -w' -o ../bin/echod-arm64 ./cmd/echod
cd ..

# Run FDT device-tree patcher and TWRP partition backup verifier tests
python3 -m unittest tools/linux/test_patch_dtb.py
python3 tools/test_verify_cronos_backup.py
```

## Key Fork Modules

| Path | Responsibility |
| :--- | :--- |
| `echod/internal/hardware/camera/` | LP64 `kd_camera_hw` + `ION` ioctl marshaling and `OV02B10` Bayer luma motion gaze |
| `echod/third_party/microwakeword/` | `dot_int8_arm64.s` ARMv8 NEON quantized wake-word dot-product kernel |
| `echod/internal/hardware/mic/` | Unmixed `Ch0`/`Ch1` PDM TDOA azimuth estimator + `Ch2`/`Ch3` `AEC3` reference |
| `echod/internal/hardware/thermal/` | Userspace `mtktscpu` frequency stepper across `FY`-binned MT8163 OPPs |
| `echod/internal/feature/robot/` | 60 Hz sensor-fusion state machine, Wyoming TTS streaming, and local VLM `look` tool |
| `echod/internal/lib/netguard/` | Post-DNS `net.Dialer.Control` guard blocking public-internet egress |
| `tools/linux/patch-dtb.py` | Appended FDT v17 carveout & SPI mic-downmix patcher across 11 `cronos` board IDs |
| `tools/verify-cronos-backup.py` | Pre-flash TWRP eMMC partition dump & checksum verifier |

## Hardware Quirks & Trade-Offs

- **`1.30 GHz` `FY` Silicon Ceiling:** Retail `cronos` boards carry `FY`-binned MT8163 silicon rated to `1.30 GHz`. `1.50 GHz` `SB` OPPs and `sym827@60` I2C buck voltage writes are intentionally avoided, and `lk` (`mmcblk0p3`) is never modified (`expdb` boot-logo writes remain 4-KiB block-aligned).
- **Userspace Thermal Dependency:** Stock `4.9.337` compiles out `CONFIG_CPU_THERMAL`, leaving only the `58 °C` `skin_virtual` emergency trip; sustained wake-word + vision workloads rely on `echod`'s userspace `mtktscpu` supervisor.
- **Physical Shutter & Mute Switches:** Closing the `gpio-499` camera shutter or latching the `gpio-384` hardware mute switch immediately zeroes luma gaze confidence and returns `closed` on `look` calls without frame-capture timeouts.
- **No Cloud Speech or Upstream OTA:** Cloud speech-to-speech providers in `echod/internal/feature/voice/realtime.go` are disabled at runtime, and `echod/internal/update/trust.go` pins this fork's Ed25519 key rather than upstream's OTA feed.

## Documentation & Attribution

- [`docs/hardware.md`](docs/hardware.md) · [`docs/building.md`](docs/building.md) · [`docs/install.md`](docs/install.md) · [`docs/reachy-bridge.md`](docs/reachy-bridge.md)
- [`docs/UPSTREAM_TECHO5_NOTES.md`](docs/UPSTREAM_TECHO5_NOTES.md) — Upstream `TECHO5` device matrix, Home Assistant setup links, and release history.
- Forked from **[`HuskerMinion/techo5`](https://github.com/HuskerMinion/techo5)** (MIT License), building on [`R0rt1z2/amonet`](https://github.com/R0rt1z2/amonet). Maintained by **[TinkeringDao Labs](https://tinkeringdao.dev)**; see [`LICENSE`](LICENSE) and [`LEGAL.md`](LEGAL.md).
