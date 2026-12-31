# EX_AM_Exclusive v0.2.1

基于 [Lauk1z/EX_AM_Exclusive](https://github.com/Lauk1z/EX_AM_Exclusive) v0.2.0 的修复版本；后者基于 [AntiOblivionis/AMExclusive](https://github.com/AntiOblivionis/AMExclusive)。保留原项目及贡献者署名，沿用 MIT 许可证。

## 修复

- 首次打开 Apple Music 并点击播放后，ASIO 现在会自动连接，不再需要拖动一次进度条或切歌。
- Apple 有时会先按一次被丢弃的 AAC/48 kHz 探测建立临时 AudioUnit 图并启动父 AudioUnit，真正的 ALAC/QLAC 解码器稍后才注册。新版本会识别并绑定这个晚到的无损解码器，而不是等待 seek/切歌触发重建图。
- 允许晚到解码器的真实采样率与探测图不同，例如用 96 kHz ALAC 解码器替换 48 kHz 探测图，并以真实解码器采样率作为图和 ASIO 输出采样率。
- 解码器注册后会自动重试绑定；Stop、Uninitialize 和 Retire 时清理晚到解码器状态。原有 WASAPI 输出、切歌路径和输出设备选择逻辑保持不变。

## 继承自 v0.2.0

- 软件内选择 WASAPI 输出设备或跟随系统默认，选择在重启和升级后保留。
- ASIO 直接输出：64 位驱动选择、左右通道配置、驱动控制面板、采样率及硬件缓冲协商。
- 手动切歌无声修复：保留延迟通知到达时继任歌曲的 PCM，并让已确认的慢速选曲绑定到旧歌曲代次。
- 驱动缺失、设备不可用、驱动重置、回调或时钟停滞时明确报告错误，不自动回退到其他后端。

## 使用

下载 `EX_AM_Exclusive.exe`，运行后选择 `1` 安装/升级；原有安装位置、内部组件名和配置路径保留，可从 v0.2.0 覆盖升级。在 Apple Music 的“设置 → 播放 → 独占输出设备”中选择设备并点击“确定”，下次打开歌曲时生效。ASIO 需另行安装厂商的 64 位驱动；默认左右通道为 `1 / 2`。关闭独占模式后可打开 ASIO 控制面板。卸载时运行同一安装器并选择 `2`。

如果此前在设置中选的是 WASAPI，升级后请确认“独占输出设备”已选择 ASIO 驱动，再打开歌曲。

## 验证

- Windows x64 Release 编译通过，安装器已重新生成并带有版本资源 `0.2.1.0`。
- `am_exclusive_runtime_tests` 10 项通过，其中新增“迟到的解码器无需 seek 自动激活”和“96 kHz 迟到解码器替换 48 kHz 探测图”。
- `am_exclusive_asio_tests` 9 项通过，安装器 `--extract-test` 校验通过。
- 实机首次播放：日志观察到 `ALAC 24-bit/48 kHz` 后约 1 秒进入 `exclusive sink active`（`ASIO · 32-bit / 48 kHz`，无 resample、无 depth reduction）；期间没有 seek/skip 意图，用户确认无需拖动进度条或切歌即出声。对应驱动遥测为 `glitches=0`、`underruns=0`。
- 实机验证环境为 Windows 11 x64、Apple Music `1.7.3.59`（包 `1.1795.15106.0`）。不同 Apple Music 版本、DAC 和驱动组合仍需自行验证。

## 许可与署名

- 原项目：[AntiOblivionis/AMExclusive](https://github.com/AntiOblivionis/AMExclusive)
- v0.2.0 改版：[Lauk1z/EX_AM_Exclusive](https://github.com/Lauk1z/EX_AM_Exclusive)
- 本 fork：[LinCTang/EX_AM_Exclusive](https://github.com/LinCTang/EX_AM_Exclusive)
- 许可证：[MIT](LICENSE)；第三方组件见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

---

# EX_AM_Exclusive v0.2.1 (English)

Maintenance release built on [Lauk1z/EX_AM_Exclusive](https://github.com/Lauk1z/EX_AM_Exclusive) v0.2.0, which in turn is based on [AntiOblivionis/AMExclusive](https://github.com/AntiOblivionis/AMExclusive). Original credits and the MIT license are retained.

## Fixed

- First play now connects to ASIO automatically after opening Apple Music; dragging the progress bar or changing tracks is no longer required.
- Apple can start a temporary AudioUnit graph from a discarded AAC/48 kHz probe before the real ALAC/QLAC decoder registers. The runtime now tracks and binds that late lossless decoder instead of waiting for a seek or track change to rebuild the graph.
- A late decoder may use a different rate from the probe graph. A 96 kHz ALAC decoder can replace a 48 kHz probe, and its real rate becomes the graph and ASIO output rate.
- Binding retries automatically after decoder registration, and late-decoder state is cleared on Stop, Uninitialize and Retire. Existing WASAPI output, track-transition handling and output-device selection are unchanged.

## Inherited from v0.2.0

- In-app WASAPI device selection or follow-system-default, preserved across restarts and upgrades.
- Direct ASIO output with 64-bit driver selection, left/right channel routing, vendor control panel, sample-rate and hardware-buffer negotiation.
- Manual track-change fixes for late skip notifications and slow confirmed selections.
- Explicit failure handling for missing drivers/devices, driver resets and stalled callbacks, without silent backend fallback.

## Usage

Download `EX_AM_Exclusive.exe` and choose `1` to install or upgrade. Existing install location, component names and settings are retained, so v0.2.0 can be upgraded in place. Open Apple Music → Settings → Playback → Exclusive output device, select the device and click Apply. ASIO requires a separately installed 64-bit vendor driver; default output channels are `1 / 2`. Turn off exclusive mode to open the ASIO control panel. Run the same installer and choose `2` to uninstall.

If the saved device was WASAPI, confirm that an ASIO driver is selected after upgrading, then open a song.

## Verification

- Windows x64 Release build passed; the installer was regenerated with version resource `0.2.1.0`.
- `am_exclusive_runtime_tests`: 10 cases passed, including late converter activation without seek and a 96 kHz late decoder replacing a 48 kHz probe graph.
- `am_exclusive_asio_tests`: 9 cases passed; the installer `--extract-test` check passed.
- On the first-play machine check, `ALAC 24-bit/48 kHz` was followed about one second later by `exclusive sink active` (`ASIO · 32-bit / 48 kHz`, no resampling or depth reduction). No seek/skip intent occurred, and the user confirmed that playback started without dragging or changing tracks. Driver telemetry reported `glitches=0` and `underruns=0`.
- The first-play check ran on Windows 11 x64 with Apple Music `1.7.3.59` / package `1.1795.15106.0`. Other Apple Music, DAC and driver combinations remain unverified.
