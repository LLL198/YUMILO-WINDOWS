# Yumilo Windows

专注于个人私有媒体库与自建媒体服务的 Windows 桌面端播放器（64 位 Windows 10 / 11），自带运行环境与 MPV 播放内核，开箱即用。本仓库仅用于分发成品便携更新包与发布说明，不托管播放器项目源码。

## 下载与运行

**[前往 Releases 下载最新 Windows x64 便携包](https://github.com/LLL198/YUMILO-WINDOWS/releases/latest)**

> **版本升级要求**：自 `1.1.1` 起调整产品架构并升级《用户协议》，**`1.1` 以下的旧版本（`1.0.x` / `0.0.x`）已停止支持，必须更新至 `1.1.1` 或更高版本后方可继续使用**。

- 完整解压压缩包后，直接运行根目录下的 `Yumilo.exe`（请保留同目录的 `app` 文件夹，无需额外安装 .NET、MPV 或解码器）。
- 用户账号、媒体库配置与播放记录独立保存在 `%LOCALAPPDATA%/Yumilo/Windows/`，程序内在线更新或手动解压覆盖均不会清除已有数据。
- 其他平台下载：[Android 手机/平板版](https://github.com/LLL198/Yumilo/releases/latest) ｜ [Android TV 电视版](https://github.com/LLL198/YUMILO-TV/releases/latest)

## 核心特性

- 📺 **自建媒体服务聚合** - 支持接入多个 Emby、Jellyfin、Plex、飞牛影视（FnNas）、Navidrome / Subsonic 音乐与 Komga 漫画服务器，支持多线路管理与跨服聚合搜索
- ☁️ **多网盘挂载与原盘播放** - 支持阿里云盘、夸克、百度网盘、115、PikPak、OpenList、WebDAV、SMB 挂载，以及本地视频、蓝光原盘 ISO / BDMV、STRM 与 CBZ / EPUB / TXT 阅读
- 🎬 **超分补帧与字幕弹幕** - 内置 FSR / Anime4K 超分、多档高刷补帧（60 / 90 / 120 / 144 帧 / 匹配屏幕刷新率）、200% 音量上限、在线字幕搜索下载与自定义弹幕渲染
- 🧩 **扩展与无感备份** - 支持轻量自定义组件、标准 M3U 直播列表，以及本地 / WebDAV 加密备份与还原

## 程序内更新

播放器启动时会在后台静默检查正式版更新，也可随时在「设置」中点击「Windows 更新」手动检查、自动校验 SHA-256 并完成升级重启。

## 反馈与赞助

- **交流群组**：[Telegram @Yumilo1](https://t.me/Yumilo1)
- **爱发电赞助**：[前往爱发电支持作者](https://ifdian.net/a/yumilo1)

## 免责声明

本项目仅供学习交流使用。Yumilo 仅作为个人私有媒体库客户端与本地播放工具，不提供、不托管、不存储也不索引任何影视、音乐或图书内容，所有播放与阅读内容均来自用户自行接入的自建服务、网盘存储或本地文件。