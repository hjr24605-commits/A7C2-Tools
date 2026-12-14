# A7C2 Tools

## 简介

本项目采用 **QAQLeonard** 大佬的电脑刷机工具，转译成手机版本，并在此基础上拓展了功能。

原版 A7C2Tools 是桌面项目，本仓库发布的是 Android 手机版 **A7C II Tools**，可以在手机上完成滤镜槽位配置、写入相机、照片调色、滤镜格式转换和快门声音自定义等操作。

内置**屏幕校准工具**（采用 Jack 的 PR），支持 A7C II 屏幕校色直刷与 BK4 诊断，手机直刷 VPH 校色（USB / Wi-Fi），包含 Display LUT 与色卡。

## 下载

- [下载 A7C2Tools.apk](https://github.com/hjr24605-commits/A7C2-Tools/releases/download/v1.0/A7C2Tools.apk)
- [Release v1.0](https://github.com/hjr24605-commits/A7C2-Tools/releases/tag/v1.0)

## 功能

- **滤镜槽位**：预设槽位（6 槽预设 · 线上 / 方案组）、自选槽位（自定 1-6 · 线上 / 本地），配置后列出 PPL1-PPL6 槽位，一键写入相机；支持 AI 对话助手搜线上滤镜、一键生成槽位。
- **照片**：自动识别相机 RAW（.ARW / .DNG / .CR3 / .NEF / .RAF）与直出 JPG / HEIC，进入全屏暗房工作室调节滤镜与光色调色，支持 16-bit RAW。
- **AI**：AI 对话控制台，支持滤镜入槽、AI 修图、格式转换、快门声音生成与改写，可搜线上预设或按描述配齐自订 1-6 槽。
- **转换**：滤镜全格式互转，支持 Adobe .xmp 预设、3D .cube LUT、Adobe .dcp 与索尼 .a7look 互转及重采样，可选 3D 网格精度；可导入照片分析配色并生成滤镜。
- **音效**：开启 / 关闭电子快门与机械扬声，自定义快门音频（支持 WAV / MP3 / M4A / FLAC / 线上音效库 / 生成测试音），AI 生成 / 修改快门音频，可重置相机全部自定义快门声音。
- **更多**：AI 大模型 API 接口与思考强度配置、USB OTG 连接与相机诊断、Wi-Fi · 蓝牙 · SSH 无线直连、运行日志与诊断导出、A7C II 屏幕校色直刷与 BK4 诊断。

## 截图

| 滤镜 | 照片 | AI | 转换 |
|---|---|---|---|
| ![滤镜](a7c2tools手机工具/screenshots/01-filter.jpg) | ![照片](a7c2tools手机工具/screenshots/02-photo.jpg) | ![AI](a7c2tools手机工具/screenshots/03-ai.jpg) | ![转换](a7c2tools手机工具/screenshots/04-convert.jpg) |

| 音效 | 更多 | 关于 | 致谢 |
|---|---|---|---|
| ![音效](a7c2tools手机工具/screenshots/05-sound.jpg) | ![更多](a7c2tools手机工具/screenshots/06-more.jpg) | ![关于](a7c2tools手机工具/screenshots/07-about.jpg) | ![致谢](a7c2tools手机工具/screenshots/08-credits.jpg) |

## 致谢

- 原作者：**QAQLeonard**，原版 A7C2Tools 桌面项目作者。
  - GitHub：https://github.com/QAQLeonard
  - 开源项目：https://github.com/QAQLeonard/a7c2-fl23-research
- 二创 / 二改作者：**Rong**，Android 移动端重构与持续二改。
- 屏幕校准工具采用 **Jack** 的 PR。
