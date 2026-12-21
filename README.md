# fas-rs-cpcs

[English](README_EN.md) · [下载 Pacer (Releases)](https://github.com/shadow3aaa/fas-rs-cpcs/releases) · [获取激活码 (爱发电)](https://afdian.com/item/37d68660fb0d11f1a9b1525400c8052f)

Android 用户态关键路径感知调频器。

## 环境要求

- `arm64-v8a`，Magisk / KernelSU / APatch
- 内核支持所需 eBPF 与硬件性能计数器特性（以 Pacer 自检为准）

## 安装与授权

- 从 [Releases](https://github.com/shadow3aaa/fas-rs-cpcs/releases) 下载安装 **Pacer** APK（内置运行组件，不提供独立模块包，核心与客户端更新均在应用内完成）
- 打开 Pacer 完成免费硬件自检，通过后可直接开启 **7 天免费试用**；**请先自检并试用，确认兼容且满意后再购买**
- 正式版激活码于 [爱发电](https://afdian.com/item/37d68660fb0d11f1a9b1525400c8052f) 获取，一机一码永久绑定（不支持换机解绑），激活后完全离线运行，同机刷机或重装联网打开即可自动恢复

## 注意事项与反馈

- 请勿与旧版 `fas-rs`、Uperf 等其他改写 `cpufreq` 频点的调度模块同时启用
- 保留 `/dev/fas_rs/mode` 与 `/sdcard/Android/fas-rs/games.toml` 接口兼容，可与 Scene 联动
- 反馈调度或自检问题请先在 **Pacer → 设置 → 导出调试信息包**，提交 [Issue](https://github.com/shadow3aaa/fas-rs-cpcs/issues) 时附上 `/sdcard/pacer-debug-*.tar.gz`（未附带调试包不予处理）

## 版权声明

Copyright © 2023-2026 `shadow3aaa`. All rights reserved.  
不带 CPCS 的开源版本见 [shadow3aaa/fas-rs](https://github.com/shadow3aaa/fas-rs)。
