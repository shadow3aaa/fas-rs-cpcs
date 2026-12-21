# fas-rs-cpcs

[简体中文](README.md) · [Download Pacer (Releases)](https://github.com/shadow3aaa/fas-rs-cpcs/releases) · [Get a License (Afdian)](https://afdian.com/item/37d68660fb0d11f1a9b1525400c8052f)

Userspace critical-path-aware CPU frequency governor for Android.

## Requirements

- `arm64-v8a` with Magisk, KernelSU, or APatch
- Kernel support for required eBPF and hardware performance counter features (verified by Pacer's built-in check)

## Setup & Licensing

- Download and install the **Pacer** APK from [Releases](https://github.com/shadow3aaa/fas-rs-cpcs/releases) (runtime components are bundled; no standalone module zip is distributed, and all updates are handled in-app)
- Launch Pacer to run the free compatibility check and start a **7-day free trial** — **always verify compatibility and test before purchasing**
- Full licenses are available on [Afdian](https://afdian.com/item/37d68660fb0d11f1a9b1525400c8052f): permanently bound to 1 device (non-transferable), 100% offline after activation, and automatically restored online after a ROM reflash or reinstall on the same device

## Notes & Bug Reports

- Do not run alongside legacy `fas-rs`, Uperf, or other modules that modify `cpufreq` policies
- Retains `/dev/fas_rs/mode` and `/sdcard/Android/fas-rs/games.toml` compatibility
- For scheduling or compatibility issues, export `/sdcard/pacer-debug-*.tar.gz` via **Pacer → Settings → Export Debug Bundle** and attach it to your [Issue](https://github.com/shadow3aaa/fas-rs-cpcs/issues) (reports without a debug bundle will be closed)

## Copyright

Copyright © 2023-2026 `shadow3aaa`. All rights reserved.  
For the open-source version without CPCS, see [shadow3aaa/fas-rs](https://github.com/shadow3aaa/fas-rs).
