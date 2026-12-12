<div align="center">

# 🎵 清旋音乐 (QingXuan Music)

**一款极简、纯粹的本地与云端双模音乐播放器 App**

[![Version](https://img.shields.io/badge/Version-v1.0.20-blue.svg?style=for-the-badge)](https://github.com/Thaolga/QingXuan-Music/releases)
[![Platform](https://img.shields.io/badge/Platform-Android-green.svg?style=for-the-badge&logo=android)](https://github.com/Thaolga/QingXuan-Music/releases)
[![License](https://img.shields.io/badge/License-All_Rights_Reserved-red.svg?style=for-the-badge)]()

无需繁杂配置，即可享受沉浸式的高品质音乐体验。

[📥 立即下载最新版 APK](https://github.com/Thaolga/QingXuan-Music/releases/latest)

</div>

---

## ✨ 核心特性

- **📁 本机曲库持久化**：导入的本地音乐永久保存在设备中，彻底告别每次重启都要重新扫描的烦恼。
- **🏷️ 智能音频解析**：自动读取本地音频的内嵌标签与高清封面，歌曲信息精准匹配。
- **🎨 OKLCH 色彩引擎**：根据当前播放的封面或歌曲，动态生成 App 全局主题色，明暗智能切换。
- **📜 逐字卡拉 OK 歌词**：支持逐字高亮显示，并自动匹配云端歌词库，沉浸感拉满。
- **📱 系统级媒体控制**：完美适配锁屏控制、通知栏媒体卡片以及蓝牙耳机线控按键。
- **☁️ 云端歌单支持**：内置云歌单拉取功能，支持自定义歌单源地址。

---

## 🚀 安装指南

1. 前往本仓库的 **[Releases](https://github.com/Thaolga/QingXuan-Music/releases)** 页面。
2. 下载最新版本的 `.apk` 安装包。
3. 在安卓手机上安装并打开即可使用。
4. *(建议)* 首次打开时，请允许“通知”权限，以便获得完整的锁屏与通知栏媒体控制体验。

---

## 🛠️ 技术架构

> 本项目采用跨平台混合开发架构 (Hybrid App)，底层依赖原生系统服务。

- **UI 与逻辑**：现代前端技术栈 (ES6+) / OKLCH 色彩空间
- **数据存储**：本地大文件持久化存储引擎 (IndexedDB)
- **媒体交互**：原生系统级媒体控制 (MediaSession API)
- **后台保活**：前台服务 (Foreground Service) 与音频解析标签库

---

## 📄 软件声明

**保留所有权利 (All Rights Reserved)。** 
未经作者允许，请勿将本软件用于商业用途、二次修改或重新打包发布。
