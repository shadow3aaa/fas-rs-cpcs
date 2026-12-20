# fas-rs-cpcs

[简体中文](README.md) · [Download Pacer (Releases)](https://github.com/shadow3aaa/fas-rs-cpcs/releases) · [Get a License (Afdian)](https://afdian.com/item/37d68660fb0d11f1a9b1525400c8052f)

An Android Frame-Aware Scheduler (FAS) driven by kernel eBPF critical-path tracing and CPU PMU hardware performance counters, paired with the native **Pacer** controller app.

This public repository hosts official client releases and issue tracking only. Source code is proprietary.

## How it differs from legacy fas-rs

The open-source `fas-rs` adjusted CPU frequencies purely from post-frame duration feedback. That works broadly across devices, but hits two hard limits:

1. **No visibility into what actually blocked the frame**: A rendered frame often spans the UI thread, render thread, worker pools, and Binder wakeups. Post-frame feedback cannot tell which wakeup edge or CPU cluster caused a stall.
2. **Cannot separate compute saturation from memory/lock stalls**: Reacting after a frame overruns is inherently late, while widening `margin_fps` wastes power by boosting frequencies during cache misses or synchronization waits.

`fas-rs-cpcs` (Critical-Path CPU Scheduling) moves telemetry down to the kernel and hardware counters:

- **eBPF Critical-Path Tracing**: Tracks in-frame thread wakeup chains via kernel Tracepoints and eBPF RingBuf to pinpoint the threads and clusters on the frame's critical path.
- **CPU PMU Hardware Counters**: Samples `perf_event` hardware counters (cycles/instructions) to distinguish compute-bound bursts from memory stalls before scaling frequencies.
- **Pacer Client**: Bundles the runtime module inside the APK, runs pre-purchase hardware compatibility checks, manages power modes and per-app FPS rules, and applies 2MB core hot-updates silently.

## Requirements (Check Before Purchasing)

Your device must meet all four requirements below:

- **ABI**: `arm64-v8a`
- **Root**: Magisk, KernelSU (including KSU Next / SukiSU), or APatch
- **Kernel & eBPF**: Linux `5.8+` with eBPF RingBuf and scheduler Tracepoints enabled
- **CPU PMU**: `CONFIG_HW_PERF_EVENTS` enabled with ARM PMU (`perf_event`) nodes exposed

**Always run Pacer's free compatibility check before buying a license.**  
Some custom or heavily modified kernels strip eBPF RingBuf or disable PMU counters. Download Pacer from [Releases](https://github.com/shadow3aaa/fas-rs-cpcs/releases) and launch it first — the startup check verifies Root, eBPF, and PMU support for free and blocks incompatible devices upfront.

## Setup & Activation

1. Download and install the latest `Pacer-v*.apk` from [Releases](https://github.com/shadow3aaa/fas-rs-cpcs/releases) (no separate Magisk/KSU zip download is needed; the public shell module is embedded in the APK).
2. Open Pacer and grant it Root access in your Root manager.
3. Let the startup check verify compatibility and deploy the runtime module automatically.
4. Purchase a license on [Afdian](https://afdian.com/item/37d68660fb0d11f1a9b1525400c8052f) and paste your **Afdian order number** into Pacer to activate.

### Licensing & Offline Policy

- **1 Device, Hardware-Bound**: Each license permanently binds to **1 device's hardware ID** and **cannot be self-unbound or transferred to another phone**.
- **100% Offline Runtime**: Once activated, Ed25519 verification runs locally offline with zero periodic online check-ins.
- **Automatic Restore on Reinstall**: After a factory reset or ROM reflash on the same device, open Pacer once while online — it silently restores your bound license from your hardware ID without re-entering the code.

## Usage & Advanced Configuration (`games.toml`)

Most configuration is handled directly in **Pacer** (global modes `Powersave` / `Balance` / `Performance` / `Fast`, per-app `Auto` or fixed multi-tier target FPS, per-app foreground mode switching, and Scene game-list sync).

For manual editing or scripting, `/sdcard/Android/fas-rs/games.toml` is hot-reloaded automatically via `inotify`, and `/dev/fas_rs/mode` accepts/reports `powersave`, `balance`, `performance`, or `fast`.

```toml
[config]
scene_game_list = true
auto_mode = false

[game_list]
"com.miHoYo.GenshinImpact" = [30, 60]
"com.kurogame.wutheringwaves.global" = [24, 30, 45, 60]
"com.example.game" = "auto"

[mode_list]
"com.miHoYo.GenshinImpact" = "performance"

[powersave]
margin_fps = 1.5
core_temp_thresh = 80000

[balance]
margin_fps = 1.0
core_temp_thresh = 90000

[performance]
margin_fps = 0.8
core_temp_thresh = 95000

[fast]
margin_fps = 0.5
core_temp_thresh = 95000
```

## FAQ & Troubleshooting

**Do not stack CPU frequency governors.**  
Do not run CPCS alongside legacy `fas-rs`, Uperf, or other modules that write `cpufreq` min/max policies — competing frequency writers cause severe frame-time jitter and wasted power.

**Reporting bugs:**  
In Pacer, go to **Settings → Export Debug Bundle** to pack device info, `games.toml`, and `fas_log.txt` into `/sdcard`, then attach that archive when opening an [Issue](https://github.com/shadow3aaa/fas-rs-cpcs/issues). Issues without a debug bundle cannot be diagnosed.

## License

`fas-rs-cpcs` and `Pacer` are proprietary software. Copyright (c) 2023-2026 `shadow3aaa`. All rights reserved. See [LICENSE](LICENSE) for full terms and [NOTICES](NOTICES) for third-party and eBPF probe open-source notices (`cpcs-ebpf` under MIT, `frame-analyzer-ebpf` under GPL-3.0, and legacy versions up to `gpl-final` under GPL-3.0).
