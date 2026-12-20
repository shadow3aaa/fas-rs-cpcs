# fas-rs-cpcs

[English](README_EN.md) · [下载 Pacer 客户端 (Releases)](https://github.com/shadow3aaa/fas-rs-cpcs/releases) · [获取激活码 (爱发电)](https://afdian.com/item/37d68660fb0d11f1a9b1525400c8052f)

基于内核 eBPF 关键路径追踪与 CPU PMU 硬件计数器的 Android 帧感知调度器（FAS），配套控制客户端为 **Pacer**。

本仓库是 `fas-rs-cpcs` 的公开分发与问题反馈仓库，不包含源代码。

## 和原版 fas-rs 有什么区别

原版开源 `fas-rs` 只根据已经渲染完的帧时间（Frame Time）做事后反馈调频。这套做法简单通用，但有两个绕不开的物理短板：

1. **只看结果，不知道是谁拖慢了这一帧**：游戏一帧往往横跨主线程、渲染线程、工作线程池甚至音频/Binder 唤醒。传统 FAS 不清楚当前帧的阻塞究竟发生在哪条线程、哪个核簇上，只能整机盲目拉高或压低频点。
2. **分不清「算力不够」还是「访存/同步等待」**：发生掉帧风险时往往已经滞后半拍；如果为了稳帧把 `margin_fps` 放宽，又会在缓存未命中或锁等待阶段白给高频，徒增功耗和发热。

`fas-rs-cpcs`（Critical-Path CPU Scheduling）把观测点下沉到了内核与硬件层：

- **eBPF 关键路径追踪**：通过内核 Tracepoint 与 eBPF RingBuf 实时还原每一帧内部的跨线程唤醒链（Critical Path），定位真正决定帧耗时的关键线程与所在 CPU 簇。
- **CPU PMU 硬件计数器采样**：结合 `perf_event` 读取指令与周期等底层硬件指标，区分计算密集负载与访存停顿，按实际微架构需求给频点。
- **原生客户端 Pacer**：内置运行组件自动安装、兼容性自检、四档模式切换、分应用帧率/模式规则管理以及核心热更新，不再依赖手刷模块包或手写 TOML。

## 运行环境要求（购买前必看）

并非所有设备与内核都能运行 CPCS。你的设备必须同时满足以下条件：

- **架构**：`arm64-v8a`
- **Root 环境**：Magisk、KernelSU（含 KSU Next / SukiSU）或 APatch
- **内核版本与 eBPF**：Linux `5.8` 及以上，且内核开启了 eBPF RingBuf 与调度相关 Tracepoint
- **硬件性能计数器**：内核开启了 `CONFIG_HW_PERF_EVENTS`，向系统暴露了 ARM CPU PMU（`perf_event`）设备节点

**请务必先安装客户端跑自检，再购买激活码。**  
部分第三方魔改内核或老旧 GKI 分支会阉割 eBPF RingBuf 或屏蔽 PMU 计数器。直接从 [Releases](https://github.com/shadow3aaa/fas-rs-cpcs/releases) 免费下载安装 Pacer，打开后启动页会依次检查 Root、eBPF 与 PMU 可用性——任何一项不过都会直接拦截并给出原因，不要在未通过自检的设备上购买激活码。

## 安装与激活

1. 前往 [Releases](https://github.com/shadow3aaa/fas-rs-cpcs/releases) 下载最新 `Pacer-v*.apk` 并安装（客户端无需额外手动刷入模块 zip，APK 内已打包公开运行组件）。
2. 打开 Pacer，在你的 Root 管理器中为 Pacer 授予 Root 权限。
3. 等待启动页完成环境可用性自检与 `fas-rs` 运行组件自动部署（KernelSU / APatch 安装模块后通常可直接生效，若提示未就绪可重启一次系统）。
4. 自检通过后进入激活页，前往 [爱发电商品页](https://afdian.com/item/37d68660fb0d11f1a9b1525400c8052f) 购买激活码，复制**爱发电订单号**粘贴到客户端即可激活。

### 授权与离线策略

- **一机一码永久绑定**：每个订单号/激活码仅限绑定 **1 台**设备的硬件指纹，**绑定后不支持自助解绑或换机迁移**。
- **完全离线运行**：激活完成后，许可证与加密调度核心均保存在本机离线验签运行，日常使用和开机自启不需要联网，也没有周期性在线心跳。
- **重装/刷机自动恢复**：同一台设备双清、刷机或重装系统后，只要硬件本身未变，重新安装 Pacer 并在联网状态下打开一次，客户端会凭本机硬件指纹自动静默恢复原有授权，无需重新输入订单号。

## 使用说明

日常使用直接在 **Pacer** 客户端内操作即可：

- **主页**：查看守护进程运行状态，切换全局四档性能模式（`省电` / `均衡` / `性能` / `极速`），开关「自动模式切换」与「同步 Scene 游戏列表」。
- **配置页**：按档位调整帧率余量（`margin_fps`）与核心温控阈值（`core_temp_thresh`），保存后守护进程通过 `inotify` 立即热加载生效。
- **应用页**：为指定游戏开启调度，默认使用**自适应帧率**（自动跟随游戏实际渲染帧率），也可手动指定单档或多档目标帧率（如 `60` 或 `30 / 60 / 120`），并可单独指定该游戏在前台时使用的性能模式。
- **更新机制**：当仅调度核心有优化时，Pacer 会在后台静默完成约 2MB 的核心热更新；当客户端 APK 有新版本时，应用内会弹出更新日志并自动选择可用的下载源（GitHub Release 或国内镜像），直接覆盖安装即可，授权与配置均会保留。

## 进阶配置文件（`games.toml`）

如果你习惯直接改配置文件或对接外部脚本，配置文件路径依然保持在 `/sdcard/Android/fas-rs/games.toml`，修改保存后即时生效；运行模式节点依然位于 `/dev/fas_rs/mode`（可读写 `powersave`、`balance`、`performance`、`fast`）。

```toml
[config]
scene_game_list = true
auto_mode = false

[game_list]
"com.miHoYo.Yuanshen" = [30, 60]
"com.miHoYo.hkrpg" = [30, 60]
"com.kurogame.mingchao" = [24, 30, 45, 60]
"com.tencent.tmgp.sgame" = [30, 60, 90, 120]
"com.example.game" = "auto"

[mode_list]
"com.miHoYo.Yuanshen" = "performance"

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

- `game_list`：支持 `"auto"`（自适应跟随渲染帧率）、单个整数或候选帧率数组。
- `mode_list`：当 `auto_mode = true` 时生效，指定应用切到前台时自动切换的性能模式；未单独指定的应用回退到当前全局模式。
- `margin_fps`：允许低于目标帧率的容差（单位 fps）。在 Pacer 图形界面中调节范围为 `0.5 ~ 1.5`；手改配置文件仍兼容高阶按帧率覆盖写法。
- `core_temp_thresh`：触发内置温控压频的核心温度（单位 `0.001℃`，如 `90000` 表示 `90℃`），填 `"disabled"` 则关闭内置温控。

## 常见问题

**Q：能和旧版开源 `fas-rs`、Uperf 或其他调度模块同时开吗？**  
A：不能与旧版 `fas-rs` 共存（Pacer 部署模块时会自动清理旧版 `fas-rs` / `fas_rs` 目录）。也不要与 Uperf、FDE、各类通用升频/调频模块同时启用——多个程序同时写 `cpufreq` 频点上下限会互相打架，导致帧时间剧烈抖动或功耗失控。不碰 `cpufreq` 频点策略的纯游戏线程绑核工具通常不冲突，但遇到异常请先单挂 CPCS 排查。

**Q：为什么开了 CPCS 在某些场景还是掉帧或锁频？**  
A：CPCS 只负责按帧关键路径负载精准分配 CPU 频点，解决不了两类外部限制：一是 GPU 渲染本身跑满算力上限；二是系统原厂温控（如 `thermal-engine` / `mi_thermald`）在高温下把大核最高频死锁在极低频点（例如 1.4GHz）。如果确认是系统温控过早介入导致上限被锁死，需要自行适当放宽系统温控策略。

**Q：和 Scene 工具箱是什么关系？**  
A：两者互相独立，Pacer 本身已经内置完整的模式切换与分应用配置界面，不装 Scene 完全不影响使用。同时保留了 `/dev/fas_rs/mode` 与 `vtools` 接口兼容，习惯用 Scene 的用户依然可以在 Scene 中联动切换模式。

**Q：遇到 Bug 或某个游戏帧率识别异常怎么反馈？**  
A：请先在 Pacer 客户端进入 **设置 → 导出调试信息包**（会在 `/sdcard` 生成包含设备内核信息、`games.toml` 与 `fas_log.txt` 的压缩包，不包含任何隐私密钥），然后在本仓库提交 [Issue](https://github.com/shadow3aaa/fas-rs-cpcs/issues) 并附上该调试包。没有附带调试日志的「卡了 / 没效果」反馈无法定位原因，恕不处理。

## 许可证与开源声明

`fas-rs-cpcs` 及配套客户端 `Pacer` 为专有商业软件，版权归 `shadow3aaa` 所有。未经书面许可，禁止复制、重新分发、修改、逆向工程或用于商业用途，完整条款见 [LICENSE](LICENSE)。

- 历史开源版本（截至 `gpl-final` 标签）仍按 GPL-3.0 协议在原仓库保留。
- 内核态 eBPF 探针源码按各自开源协议单独公开（`cpcs-ebpf` 为 MIT，`frame-analyzer-ebpf` 为 GPL-3.0），第三方依赖许可证声明汇总于 [NOTICES](NOTICES)。
