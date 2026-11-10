# 06 CEF 参数配置

> 插件运行期参数通过项目 ini 文件中的 **`[WebNative]` 配置节** 统一管理。本章列出全部配置项、默认值、用途与推荐组合。

---

## 1. 配置文件位置

插件的 ini 配置写入项目的 `Config/DefaultGame.ini`（开发期）或打包后 `Saved/Config/<平台>/Game.ini`：

<div align="center">
  <img src="images/cef-01-ini-location.png" alt="DefaultGame.ini 配置位置" width="80%">
  <br>
  <em>图 6-1 DefaultGame.ini 配置位置</em>
</div>

```ini
[WebNative]
; ===== 常规 =====
clear_cache=false
clear_log=true
offgpu=false
touch_events=true
keyboard_f5=false
ctrl_scale=false
gpu_shared_mutex_per_adapter=false
multi_open=false
linux_single_process=false

; ===== Linux 加速选路（可选，仅 Linux 生效；不写则按显卡自动选路）=====
; gpu_raster：CEF 是否启用 GPU 光栅（--enable-gpu 系列开关）
; shared_texture：是否请求并导入 dma-buf 共享纹理
; 详见 5.3 小节
; gpu_raster=1
; shared_texture=0

; ===== 调试与性能 =====
show_cef_performance_monitor=true
show_download_notification=true
debugging_port_min=19223
debugging_port_max=19262

; ===== CEF 命令行 =====
cefcore=disable-web-security no-proxy-server allow-file-access-from-files allow-universal-access-from-files allow-running-insecure-content allow-insecure-localhost
cef_args=
```

> 修改配置后需要**完整退出并重启应用**（尤其 `linux_single_process`、`multi_open` 等进程级选项）。

---

## 2. 常规设置

| 配置键                           | 类型 | 默认值    | 用途                                                                                                                                                 |
| -------------------------------- | ---- | --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `clear_cache`                  | bool | `false` | 退出时删除 CEF 缓存（Cookie、LocalStorage 等）                                                                                                       |
| `clear_log`                    | bool | `true`  | 退出时删除 CEF 日志目录                                                                                                                              |
| `offgpu`                       | bool | `false` | 禁用 GPU 加速渲染，强制 CPU 软渲染（虚拟化/兼容性环境）                                                                                              |
| `touch_events`                 | bool | `true`  | 启用触摸输入                                                                                                                                         |
| `keyboard_f5`                  | bool | `false` | 允许 F5 刷新网页                                                                                                                                     |
| `ctrl_scale`                   | bool | `false` | 允许 Ctrl + 滚轮缩放网页                                                                                                                             |
| `gpu_shared_mutex_per_adapter` | bool | `true`  | 按 GPU 适配器限制共享纹理并发数多实例场景如果GPU有压力建议true                                                                                       |
| `multi_open`                   | bool | `false` | 多实例多开：`false` 时单实例独占锁（锁文件 `Saved/WebNativeBrowser/.wnb_instance.lock`，被占用自动回退多开）；`true` 时每实例独立缓存/日志目录 |
| `linux_single_process`         | bool | `false` | 如遇到国产CPU和GPU平台下视频无法播放,建议设置成true                                                                                                  |
| `gpu_raster`                   | bool | 自动    | **仅 Linux**。是否让 CEF 走 GPU 光栅（注入 `--enable-gpu` / `--enable-gpu-compositing` / `--enable-gpu-rasterization` / `--ignore-gpu-blocklist`）。不写时按显卡自动选路（见 5.3） |
| `shared_texture`               | bool | 自动    | **仅 Linux**。是否请求并导入 CEF 的 dma-buf 共享纹理。`0` 表示绕过 DMA-BUF，改走 GPU 光栅整帧读回（见 5.3）                                          |

---

## 3. 调试与性能

| 配置键                           | 类型 | 默认值    | 用途                                                                                                           |
| -------------------------------- | ---- | --------- | -------------------------------------------------------------------------------------------------------------- |
| `show_cef_performance_monitor` | bool | `false` | 浏览器左下角实时性能叠加层（FPS / 内存 / 渲染模式）                                                            |
| `show_download_notification`   | bool | `true`  | 显示内置下载进度条与完成/失败提示；`false` 时仅广播 JS 下载事件（见 [07-文件上传下载](https://github.com/starTechnology1994/uewebbrowser/wiki/07-File-Workflows)） |
| `debugging_port_min`           | int  | `19223`  | DevTools 远程调试端口范围下限（`0` 表示禁用）                                                                |
| `debugging_port_max`           | int  | `19262`  | 端口范围上限，范围内自动选择首个可用端口                                                                       |
| `accel_fallback_after_pageload` | float | `2.0`  | 页面加载完成后仍未收到加速帧多少秒即降级到下一档；同时作为 dma-buf 空帧宽限时长。范围 0.5~60，见 5.5 |
| `accel_watchdog_timeout`       | float | `3.0`   | 兜底看门狗：自浏览器创建或最后一帧加速帧起，超过该秒数没有加速帧即降级。覆盖页面加载事件不触发的场景。范围 0.5~60 |
| `empty_frame_grace`            | bool | `true`  | dma-buf 空帧探测是否使用时间窗（按上面的宽限时长）而不是「连续 3 帧空」即降级。`false` 复现旧行为，见 5.5 |
| `alpha_mask_reduce`            | string | `simd` | 鼠标穿透命中检测的 alpha 掩码归约方式：`simd`（SSE2，结果与 `full` 严格等价且最快）/ `sample`（采样）/ `full`（逐像素基准）。环境变量 `WNB_ALPHA_MASK_REDUCE` 可覆盖 |
| `alpha_mask_sample`            | int  | `4` | 仅 `sample` 模式：每块采样点数，可选 `0`/`1`/`4`/`16`，非法值回落 `4`。环境变量 `WNB_ALPHA_MASK_SAMPLE` |
| `alpha_mask_skip_empty`        | bool | `true` | CEF 报告无脏区且几何未变时复用上一帧掩码，避免每帧全量重扫。环境变量 `WNB_ALPHA_MASK_SKIP_EMPTY=0` 可关闭 |
| `alpha_mask_confirm`           | bool | `true` | 仅 `sample` 模式：对采样判定为透明的块再做精确全扫，消除误穿透。环境变量 `WNB_ALPHA_MASK_CONFIRM=0` |

> 开启远程调试后，可在 Chrome/Edge 访问 `http://127.0.0.1:<端口>` 调试任意页面；端口仅绑定本机回环地址。焦点在网页按快捷键Ctrl+F12既可以打开

---

## 4. 权限策略（18 项）

插件内置 **18 项权限开关** + 1 个兜底开关，默认放行主流网页能力，可按项目安全策略整体收紧。

### 4.1 全局策略

| 配置键                       | 默认值    | 用途                                                                 |
| ---------------------------- | --------- | -------------------------------------------------------------------- |
| `media_permission_policy`  | `allow` | 媒体设备（摄像头/麦克风）全局策略：`allow` / `deny` / `prompt` |
| `permission_prompt_policy` | `allow` | 通用权限弹窗全局策略，取值同上                                       |

- `allow`：插件直接放行，不弹窗。
- `deny`：插件直接拒绝。
- 其他值（如 `prompt`）：交还 CEF 原生权限弹窗。

### 4.2 单项权限开关

| 配置键                             | 默认值    | 对应权限                                                    |
| ---------------------------------- | --------- | ----------------------------------------------------------- |
| `allow_microphone`               | `true`  | 麦克风（音频采集）                                          |
| `allow_camera`                   | `true`  | 摄像头（视频采集）                                          |
| `allow_desktop_capture`          | `true`  | 屏幕/桌面捕获（含系统音频）                                 |
| `allow_clipboard`                | `true`  | 剪贴板读写                                                  |
| `allow_geolocation`              | `true`  | 地理位置                                                    |
| `allow_notifications`            | `true`  | 桌面通知                                                    |
| `allow_local_network_access`     | `true`  | 本地网络访问                                                |
| `allow_file_system_access`       | `true`  | File System Access API（含磁盘配额）                        |
| `allow_pointer_lock`             | `true`  | 指针锁定（游戏场景）                                        |
| `allow_keyboard_lock`            | `true`  | 键盘锁定                                                    |
| `allow_storage_access`           | `true`  | 第三方存储访问                                              |
| `allow_protected_media`          | `true`  | EME / Widevine DRM 受保护媒体                               |
| `allow_local_fonts`              | `true`  | 本地字体枚举                                                |
| `allow_midi_sysex`               | `false` | MIDI SysEx                                                  |
| `allow_multiple_downloads`       | `true`  | 多文件并发下载                                              |
| `allow_window_management`        | `true`  | 多屏/窗口管理                                               |
| `allow_extended_reality`         | `false` | WebXR（AR / VR / 手势追踪）                                 |
| `allow_other_permission_prompts` | `false` | **兜底开关**：`true` 时所有未列出的权限请求一律放行 |

> 说明：单项开关同时作用于媒体访问与权限弹窗两条路径；`allow_other_permission_prompts=false` 时，未列入上表的权限请求默认拒绝。

**安全建议：** 面向公开客户的正式产品，建议按业务需要将不使用的权限设为 `false`，例如：

```ini
allow_geolocation=false
allow_notifications=false
allow_midi_sysex=false
allow_extended_reality=false
allow_other_permission_prompts=false
```

---

## 5. CEF 命令行参数

通过两个自由字符串键向 CEF 注入命令行开关：

| 配置键       | 默认值                                                                                                                                                          | 作用范围                                                                                       |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `cefcore`  | `disable-web-security no-proxy-server allow-file-access-from-files allow-universal-access-from-files allow-running-insecure-content allow-insecure-localhost` | 影响**所有子进程**（GPU / 网络 / 渲染），以 `--开关` 形式注入                          |
| `cef_args` | 空                                                                                                                                                              | 仅**渲染进程**参数，如 `show-background-color background-color=0x00000000`（透明背景） |

### 5.1 透明背景

需要透明页面叠加到三维场景时：

```ini
cef_args=show-background-color background-color=0x00000000
```

同时网页本身需要：

```css
html, body { background: transparent; }
```

### 5.2 关闭跨域限制

开发期调试跨域接口可临时移除 `disable-web-security` 之外的限制（默认值已包含 `no-proxy-server` 等，生产环境请按安全策略评估）。

### 5.3 Linux 加速选路：gpu_raster / shared_texture

Linux 下的出帧有三档加速路径，插件按能力从高到低选择，失败只降不升：

| 档位 | 含义 | 适用 |
| --- | --- | --- |
| **DMA-BUF** | CEF 在 GPU 侧画好后把 dma-buf 交给插件导入成纹理，零拷贝 | Intel / AMD / 砺算等能对外共享的显卡 |
| **GPU-Raster** | CEF 仍用 GPU 画，但每帧整帧读回 CPU 再上传（`--enable-gpu` 系列开关） | NVIDIA 独占 DRM（dma-buf 内容对第三方上下文不可见） |
| **CPU** | `--disable-gpu` 纯软件渲染 | `offgpu=true`，或前两档都不可用 |

两个配置键控制**起点**：

| 配置 | 效果 |
| --- | --- |
| 两个都不写 | **推荐**。自动检测显卡：NVIDIA 独占 DRM 时跳过 DMA-BUF 直接 GPU-Raster；其余厂商先试 DMA-BUF，失败自动降级并打印日志 |
| `shared_texture=0` | 强制绕过 DMA-BUF，直接走 GPU 光栅整帧读回；N 卡无头机建议显式配置 |
| `gpu_raster=0` + `shared_texture=0` | 纯 CPU（等价 `offgpu=true`，但保留显式控制权） |
| `gpu_raster=0` + `shared_texture=1` | 不开启 GPU 光栅，仍请求共享纹理（不推荐，仅排障用） |

N 卡无头 / 云渲染环境推荐：

```ini
[WebNative]
gpu_raster=1
shared_texture=0
```

> 这两个键**只影响 Linux**：Windows 分支不读取，行为零变化。

现场排障可用环境变量临时覆盖 ini（优先级最高）：

```bash
WNB_GPU_RASTER=0 WNB_SHARED_TEXTURE=1 ./YourGame
```

日志排查：搜索 `[WNB] GPU detect` 看识别到的厂商与适配器名；搜索 `[WNB] accel plan` 看最终档位（`tier=DMA-BUF` / `GPU-Raster` / `CPU`）；运行中降级会打印 `[WNB] accel tier: ...`。

### 5.4 命中检测 alpha 掩码（鼠标穿透）

开启鼠标穿透后，插件会把每帧 alpha 归约成一张块掩码，只有在掩码判定为透明的格子上才把点击透传给后面的 3D 场景。格尺寸由控件属性 `MouseTransparencyMaskBlockSize` 决定（默认 8）。

`alpha_mask_reduce` 三档：

| 取值 | 行为 | 适用 |
| --- | --- | --- |
| `simd`（默认） | SSE2 `pmaxub` 对每个 8×8 块取逐字节最大值，**与 `full` 逐字节一致**，不是采样，不会误判 | 生产推荐 |
| `sample` | 按 `alpha_mask_sample` 取点，配合 `alpha_mask_confirm` 复核 | 仅对照排查 |
| `full` | 逐像素扫描（历史实现） | 性能基线 |

实测归约耗时中位：1080p 0.96 → 0.39 ms/帧（-59%），4K 3.99 → 1.85 ms/帧（-53%），限核 4090/3060 约 -80%。叠加 `alpha_mask_skip_empty=1` 会跳过无脏区帧的重复全扫，消除周期性卡顿。

```ini
[WebNative]
; 默认即最优，通常无需配置
alpha_mask_reduce=simd
alpha_mask_skip_empty=1
```

> `simd` 仅在 `BlockSize=8` 时启用；改成 4 或 16 会回落到精确标量扫描（结果正确但无加速）。
>
> 该优化不作用于 Windows 默认共享纹理档（该档不构建 CPU 掩码）；对 Linux GPU-Raster/CPU 档和 Windows `offgpu=true` 生效。
>
> 现场排查：`[WNB][ALPHA] rebuild=.. rects=.. mode=.. skip=.. cost=..ms`，默认 60 秒一条；怀疑误穿透时可用 `alpha_mask_reduce=full` 对照。

### 5.5 加速降级与超时

加速路径是「DMA-BUF → GPU-Raster → CPU」只降不升。插件有两道自动降级判据，都可调：

| 配置键 | 默认 | 触发条件 | 适用场景 |
| --- | --- | --- | --- |
| `accel_fallback_after_pageload` | `2.0` 秒 | CEF 页面加载完成后，仍未收到任何加速帧 | 加速通道已建立但拿不到帧（dma-buf 内容不可见等） |
| `accel_watchdog_timeout` | `3.0` 秒 | 自浏览器创建或最后一帧加速帧起，超过该时长没有任何加速帧 | 页面加载事件本身没触发（加载中断、渲染进程崩溃、about:blank 启动） |

`empty_frame_grace` 控制 dma-buf 空帧探测的判据：

- `true`（默认）：连续空帧持续达到 `accel_fallback_after_pageload` 才降级。CEF 合成器预热期的前几帧本来就可能是空的，约 0.1 秒的空帧不该被判死
- `false`：恢复旧规则「连续 3 帧空即降级」，可用来逐位复现历史行为

```ini
[WebNative]
; 默认值适合绝大多数场景，通常无需配置
accel_fallback_after_pageload=2.0
accel_watchdog_timeout=3.0
empty_frame_grace=1
```

> 冷启动很慢的现场（页面巨大、首帧渲染超 2 秒）可以把 `accel_fallback_after_pageload` 调大，避免刚启动就误降到 CPU 档后再也回不去——降级是粘性的，只能重启进程恢复。
>
> 环境变量覆盖：`WNB_EMPTY_FRAME_GRACE=0` 关闭时间窗；`WNB_ALLOW_GPU_REENABLE` 允许粘性降级后重新启用 GPU。
>
> 排查日志：`[WNB] accel fallback config: accel_fallback_after_pageload=.. accel_watchdog_timeout=.. empty_frame_grace=..`（启动时一条）、`[WNB] dma-buf empty-frame probe: empty=.. elapsed=.. grace=..`（空帧探测，限流）、`[WNB] accel tier: ...`（实际降级）。

---


## 6. 常见配置组合

| 场景                 | 推荐配置                                                                  |
| -------------------- | ------------------------------------------------------------------------- |
| 通用业务 UI          | 保持默认即可                                                              |
| 大屏/展厅（多开）    | `multi_open=true`、`gpu_shared_mutex_per_adapter=false`               |
| 虚拟机/国产 GPU 兼容 | `offgpu=true`（或 Widget 关闭 GPU 加速）、`linux_single_process=true` |
| Linux N 卡无头/云渲染 | `gpu_raster=1`、`shared_texture=0`（详见 5.3）                         |
| 严格权限的产品       | `permission_prompt_policy=deny` + 按需开启单项权限                      |
| 性能分析             | `show_cef_performance_monitor=true`                                     |

---

## 下一步

- Widget 层参数：[03-WebNativeWidget 参数配置](https://github.com/starTechnology1994/uewebbrowser/wiki/03-Widget-Configuration)
- 下载提示与文件流程：[07-文件上传下载](https://github.com/starTechnology1994/uewebbrowser/wiki/07-File-Workflows)
