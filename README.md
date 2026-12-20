# 轻任务管理器（FlowTask）

一款轻量、顺滑的 Windows 10/11 任务管理器。只保留原版任务管理器的“性能”和“进程”页面，并重新设计了界面与交互。

**当前版本：v1.2.3**

**官网：** <https://jimmynuo666.github.io/FlowTask/> · **隐私政策：** <https://jimmynuo666.github.io/FlowTask/privacy.html> · **帮助与支持：** <https://jimmynuo666.github.io/FlowTask/support.html>

> 本仓库仅提供发布包、截图和使用说明，不包含源代码。

## 下载

| 版本 | 说明 | 下载 |
| --- | --- | --- |
| 安装版（推荐） | 向导式安装，可自选安装位置，升级时清理旧文件，支持应用内更新与卸载 | [FlowTask-Setup-1.2.3.exe](https://github.com/Jimmynuo666/FlowTask/releases/download/v1.2.3/FlowTask-Setup-1.2.3.exe) |
| 免安装版 | 解压即用，无需安装 | [FlowTask-Portable-1.2.3.zip](https://github.com/Jimmynuo666/FlowTask/releases/download/v1.2.3/FlowTask-Portable-1.2.3.zip) |

更多版本请前往 [Releases](https://github.com/Jimmynuo666/FlowTask/releases)。

## 主要功能

- **性能**：CPU、内存、磁盘、GPU、网络实时图表与详细信息。
- **硬件信息**：CPU 型号与核心/线程数、内存类型/频率/模块、集成显卡与独立显卡分别识别并展示，可点击切换。
- **进程**：应用/后台进程分组、CPU/内存/磁盘/GPU 占用、搜索、排序、运行新任务、结束任务、进程属性、打开文件所在位置。
- **界面**：轻量自绘界面、浅色/深色主题、高刷新率同步帧时钟、页面平滑过渡。
- **更新**：支持应用内检查更新、配置更新源和自动更新。
- **安装与卸载**：可自定义安装位置，升级时自动清理旧版本文件，支持在应用内或系统设置中卸载。

## 截图

![性能页](docs/performance.png)
![独立显卡与集成显卡](docs/gpu.png)
![进程页](docs/processes.png)
![深色主题](docs/dark.png)

## 系统要求

- Windows 10（1809 或更高版本）/ Windows 11
- .NET Framework 4.7.2（Windows 10 1809+ 与 Windows 11 默认包含）
- 安装版按当前用户安装，无需管理员权限

## 安装与卸载

1. 下载并运行 `FlowTask-Setup-1.2.3.exe`，按向导选择安装位置。
2. 安装程序会创建开始菜单快捷方式，并可选择创建桌面快捷方式。
3. 可在应用内菜单“卸载轻任务管理器”或系统“设置 → 应用”中卸载。

免安装版解压后直接运行 `FlowTask.exe` 即可。

## 自动更新

应用默认不启用更新源。可在应用内菜单“设置更新源…”中填写 `update.json` 的完整地址，也支持本地文件路径或 `http/https` 地址。设置保存在当前用户目录，升级后仍然有效。

## v1.2.3 更新说明

1. 进一步降低 CPU 与内存占用：性能页不再每秒枚举全部进程和逐进程 GPU 数据，进入进程页后才按需采集，并复用最近一次缓存。
2. 窗口失焦时停止高频核心动画和图表自适应；最小化时暂停采样并释放工作集，恢复后自动继续。
3. 保留 VSync 帧时钟、高刷新率适配、窗口内页面滑入过渡，以及性能页、进程页、硬件信息、自动更新和卸载等全部功能。

## 隐私说明

本程序不收集、不上传个人数据。自动更新仅在配置了更新源时读取清单并下载安装包；查看进程、硬件和性能数据都在本机完成。完整说明请查看 [隐私政策](https://jimmynuo666.github.io/FlowTask/privacy.html)。
