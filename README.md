# Astrspire Serial

适用于 macOS 的原生串口终端和八通道波形工具，支持 Apple Silicon（M 系列），最低 macOS 14。

**[下载安装包](https://github.com/2025040064/Astrspire-Serial/releases/tag/v1.4.0-beta.2)** · [安装及更新说明](INSTALL.md) · [版本记录](CHANGELOG.md) · [验收范围](VALIDATION.md)

当前版本：1.4 Beta 2，版本 1.4.0，build 6。**临时签名、未经过 Apple 公证的内测版**，首次启动可能被 macOS 限制。

## 功能

- 通用串口入口：STM32、RA、ESP32 及 Linux 开发板；UART 参数由固件约定。
- UTF-8 / HEX 发送、发送限速保护、低速兼容模式、取消发送、收发日志。
- FireWater / JustFloat 八通道波形、CSV 和图片导出。
- 四套主题、明暗模式、顶部玻璃、字号与换行设置。
- 手动记录、便携预设、用途模板和搜索帮助。
- 应用内检查、下载、签名校验及重启更新；自动检查默认关闭。

## 下载与隐私

首次使用下载 DMG 并将应用拖到 Applications；ZIP 也可手动安装，之后可在软件内更新。1.4 Beta 1 及更早版本需先手动安装一次新版。

不收集分析数据，不上传串口数据。偏好和发送历史保存在本机；连续通信记录仅在手动记录或导出时写盘。更新检查及下载会访问 GitHub。当前没有完整 ANSI 交互终端、SSH 或烧录功能。

本仓库仅用于闭源应用的二进制发行与公开说明，不提供应用源代码。GitHub 自动生成的 Source code 压缩包只包含本发行仓库的说明和更新信息。

第三方许可见 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) 及 licenses 目录。问题可通过本仓库 Issues 反馈；请勿公开通信载荷、凭据或设备序列号。
