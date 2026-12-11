# Usic 安装包

Android 在线音乐播放器。视觉参考 SaltPlayer 12.9.0，音乐能力基于 LX Music 移动版，提供音源导入、五平台搜索、在线播放、歌词、收藏和自建歌单。

本仓库用于公开分发 APK、版本信息和发布说明。工程源码、产品规格与任务保存在独立的私有仓库。

## 下载

当前版本：[0.1.1 公开测试版](https://github.com/UtadaWzw/Usic-Releases/releases/tag/v0.1.1)。支持 Android 10 及以上。

| 安装包 | 适用设备 |
| --- | --- |
| [ARM64](https://github.com/UtadaWzw/Usic-Releases/releases/download/v0.1.1/usic-v0.1.1-arm64-v8a.apk) | 常见 64 位安卓手机和平板，优先选择 |
| [ARMv7](https://github.com/UtadaWzw/Usic-Releases/releases/download/v0.1.1/usic-v0.1.1-armeabi-v7a.apk) | 32 位 ARM 设备 |
| [通用包](https://github.com/UtadaWzw/Usic-Releases/releases/download/v0.1.1/usic-v0.1.1-universal.apk) | 不确定架构时选择 |
| [x86_64](https://github.com/UtadaWzw/Usic-Releases/releases/download/v0.1.1/usic-v0.1.1-x86_64.apk) | 64 位 x86 安卓设备或模拟器 |
| [x86](https://github.com/UtadaWzw/Usic-Releases/releases/download/v0.1.1/usic-v0.1.1-x86.apk) | 32 位 x86 安卓设备或模拟器 |

安装包校验：[SHA256SUMS.txt](https://github.com/UtadaWzw/Usic-Releases/releases/download/v0.1.1/SHA256SUMS.txt)。

0.1.1 修复通知权限操作后的启动崩溃，沿用测试签名，可直接覆盖安装旧版并保留数据；可独立运行，无需开发服务器。安装后在“音源管理”中导入兼容 LX 安卓协议的 `.js` 文件或 HTTP/HTTPS 链接，并点击启用，再搜索歌曲。应用不预置可播放音源。

## 测试范围

已通过类型检查、代码检查、8 项自动测试，以及主要模拟器流程。实际验证包括五平台搜索、受控音源导入与播放、歌单和队列、备份恢复、主题、后台和锁屏控制。

外部候选音源的运行兼容性，以及真机耳机/蓝牙按键、音频焦点和厂商后台策略仍待验证。实际可播放平台和音质取决于导入音源。

## 版本信息

[release.json](./release.json) 为机器可读版本清单，包含各架构下载地址、版本号、大小和 SHA-256。当前 APP 尚未接入应用内更新；该清单为后续接入准备。

## 来源与许可

Usic 包含修改后的 [LX Music Mobile](https://github.com/lyswhut/lx-music-mobile) 代码，保留 Apache-2.0 许可与原作者署名；[SaltPlayer 12.9.0](https://github.com/Moriafly/SaltPlayerSource/releases/tag/12.9.0) 为视觉参考。Usic 是独立项目。

完整许可见 [LICENSE](./LICENSE)，修改与来源声明见 [NOTICE](./NOTICE)，应用内也可离线查看许可。
