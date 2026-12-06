<p align="center">
    <img width="72" height="72" alt="Such Music 图标" src="icon.png" />
</p>
<h1 align="center">Such Music</h1>
<p align="center">Avalonia 驱动的下一代音乐播放器</p>
<p align="center">
    <a href="https://github.com/Enzymeym/SuchMusic-NG">Legacy 版本（Electron）</a>
</p>
<p align="center">
    <img src="https://img.shields.io/badge/avalonia-12.2%2B-orange.svg?style=flat-square" alt="Avalonia 12.2+">
    <img src="https://img.shields.io/badge/.net-10.0%2B-lightgrey.svg?style=flat-square" alt=".NET 10.0+">
    <img src="https://img.shields.io/badge/rust-stable-dea584.svg?style=flat-square" alt="Rust">
    <img src="https://img.shields.io/badge/platform-Windows-0078d4.svg?style=flat-square" alt="Windows">
    <img src="https://img.shields.io/badge/license-AGPLv3-red.svg?style=flat-square" alt="AGPLv3">
</p>

---

> 这是 SuchMusic (Legacy) 的完全重构版本：从 Electron 多进程迁到 **Avalonia 12 + .NET 10 单进程**，目标是一个可插拔、占用友好的跨平台播放器。
>

## 项目特性

- ⚡ **Rust 音频引擎** —— WASAPI 输出（共享 / 独占）、交叉淡化、在线流带自定义请求头；解码基于 Symphonia（MP3 / FLAC / WAV / AAC / OGG / Opus / ALAC）
- 📝 **逐字歌词** —— LRC / TTML / QRC / YRC / 纯文本，缺失歌词自动在线补全（网易云 / QQ）
- 🔌 **四生态插件宿主** —— Jint 纯托管 JS 引擎，兼容 Such v2 / 洛雪 / MusicFree / 澜音
- 🔐 **插件权限** —— network / storage 分类授权、逐插件开关、设置 schema 持久化、插件导入
- 🔍 **在线聚合搜索** —— 、多平台聚合、插件解析播放地址 / 歌词 / 封面
- 📚 **本地曲库** —— 文件夹 / 歌手 / 专辑 / 最近 / 统计页，
- 🎵 **歌单与队列** —— 收藏、用户歌单、文件夹歌单
- 🖥️ **系统集成** —— Windows SMTC，无边框自绘窗口
- 🌗 **自适应主题** —— 设计令牌驱动，深 / 浅色 + 封面取色，播放页流体渐变背景

## 构建与运行

### 环境要求

| 依赖 | 版本 | 说明 |
| --- | --- | --- |
| Windows | 10 2004 (19041) / 11 | 音频走 WASAPI，App 目标框架为 `net10.0-windows10.0.19041.0` |
| [.NET SDK](https://dotnet.microsoft.com/download) | 10.0+ | 各项目均为 `net10.0`（App 为 `net10.0-windows10.0.19041.0`） |
| [Rust](https://rustup.rs/) | stable + MSVC 工具链 | 编译 `native/such-audio` |
| PowerShell | 5.1+ | 可选，用于 `build.ps1` |

### 克隆与构建

```powershell
git clone https://github.com/Enzymeym/SuchMusic-Next.git
cd SuchMusic-Next

# 1) 编译原生音频库，产出 native/such-audio/target/release/such_audio.dll
#    该 dll 会被 SuchMusic.Audio.csproj 自动复制到输出目录
powershell -ExecutionPolicy Bypass -File native\such-audio\build.ps1
# 等价于：cargo build -p audio-ffi --release（在 native/such-audio 下执行）

# 2) 构建托管侧
dotnet build SuchMusic.Next.slnx -c Release

# 3) 运行
dotnet run --project src/SuchMusic.App -c Release
```

交叉淡化若要使用 Rubber Band 高质量变速，需要 libclang：

```powershell
$env:LIBCLANG_PATH = "<libclang.dll 所在目录>"
cargo build -p audio-ffi --release --features automix-rubberband
```

> 缺少 `such_audio.dll` 时托管侧仍能编译，但启动播放会因 P/Invoke 失败而报错。

## 开发

### 目录结构

```
SuchMusic-Next/
├── src/
│   ├── SuchMusic.App/        宿主、DI、SMTC 桥接、窗口与截图诊断入口
│   ├── SuchMusic.UI/         Views / ViewModels / 主题令牌 / 自绘控件
│   ├── SuchMusic.Core/       领域模型 + 服务接口（零 UI 依赖，可单测）
│   ├── SuchMusic.Audio/      IAudioEngine 实现 + P/Invoke → such_audio.dll
│   ├── SuchMusic.Plugins/    Jint 宿主 + such API 绑定 + 四生态运行时
│   └── SuchMusic.Data/       SQLite 曲库、扫描、歌词、歌单持久化
├── native/such-audio/        Rust workspace（audio-ffi / wasapi / dsp / decoder / stretch）
├── tools/                    ApiProbe、AudioProbe、LibraryProbe、LyricsProbe、PluginProbe
└── docs/                     ARCHITECTURE.md、阶段报告、插件兼容矩阵、截图
```

依赖规则：`Core` 不引用 Avalonia，`UI` 不直接碰 `Data` / `Audio`（只经 `Core` 接口），`Plugins` 只依赖接口。

### 自检探针

```powershell
cargo test --manifest-path native/such-audio/Cargo.toml
dotnet run --project tools/LyricsProbe
dotnet run --project tools/PluginProbe -- --offline
dotnet run --project tools/LibraryProbe
dotnet run --project tools/AudioProbe
```

### 无头截图 / 调试

`SuchMusic.App` 支持通过命令行参数直接渲染指定页面并截图（用于视觉回归）：

```powershell
# 输出到临时目录，避免覆盖 docs/shots 下的基线截图
dotnet run --project src/SuchMusic.App -- --shot tmp-shot/home.png --page home
dotnet run --project src/SuchMusic.App -- --shot tmp-shot/player.png --page player --theme dark
```

更多参数（`--q` 搜索、`--playlist-tab`、`--queue`、`--scroll-probe` 等）见 `src/SuchMusic.App/Program.cs`。

## 路线图

| 阶段 | 范围 | 状态 |
| --- | --- | --- |
| P0 | 窗口 + 设计令牌 + 导航 | ✅ |
| P1 | `audio-ffi` + 播放控制 | ✅ |
| P2 | 本地曲库迁移 | ✅ |
| P3 | 播放页 + 流体背景 + 歌词 + 交叉淡化 | ✅ |
| P4 | 在线音源 + 插件宿主 | ✅ |
| P5 | 打包 / 更新 / 迁移向导 / 跨平台 | ⬜ |

## 已知限制

- **仅 Windows**：WASAPI 与 SMTC 均为 Windows 实现，macOS / Linux 音频后端未开始
- **部分格式待接入**：APE / WavPack / DSD 在解码层标注为「需要 FFmpeg 引擎」，当前未启用
- **尚未实现**：Subsonic / Navidrome / Jellyfin / Emby、下载管理、标签编辑、频谱可视化、桌面歌词 / 任务栏歌词窗口、MPRIS / Discord RPC
- **单进程代价**：缺少 Electron 的渲染进程隔离，UI 侧未处理的异常会直接影响整个应用（崩溃边界与插件超时熔断仍在补齐）
- **无安装包**：P5 未开始，目前只能从源码运行

## 开源协议 / License

此项目以 [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html) 授权。

> [!IMPORTANT]
>
> 请务必遵守 **GNU Affero General Public License (AGPL-3.0)** 许可协议：
>
> - 在您的修改、演绎、分发或派生项目中，**必须同样采用 AGPL-3.0 许可协议**，并在适当的位置包含本项目的许可和版权信息。
> - 若您用于售卖或其他盈利用途，**必须提供本项目的源代码及原项目链接**。另外由于本项目涉及第三方，售卖后可能遭受法律或诉讼风险。
> - 如若发现违反许可协议，作者保留追究法律责任的权利。
> - **禁止在二开项目中修改程序原版权信息**（您可以添加二开作者信息）。
