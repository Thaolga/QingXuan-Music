<div align="center">

# 🎵 清旋音乐 (QingXuan Music)

**一款极简纯粹、本地 + 云端双模沉浸式音乐播放器**

[![Version](https://img.shields.io/badge/Version-v1.0.20-blue.svg?style=for-the-badge)](https://github.com/Thaolga/QingXuan-Music/releases)
[![Platform](https://img.shields.io/badge/Platform-Android-green.svg?style=for-the-badge&logo=android)](https://github.com/Thaolga/QingXuan-Music/releases)
[![License](https://img.shields.io/badge/License-All_Rights_Reserved-red.svg?style=for-the-badge)]()

零复杂配置，开箱即用，打造干净、舒适、高质感的听歌体验。

[📥 立即下载最新版 APK](https://github.com/Thaolga/QingXuan-Music/releases/latest)

</div>

---

## ✨ 核心特性

- **📁 本地曲库持久化**  
  导入的本地音乐索引自动永久保存，重启 App 无需重复扫描，曲库常驻不丢失。

- **🏷️ 智能音频标签解析**  
  自动识别本地音乐内嵌信息，精准匹配歌曲标题、歌手、专辑与高清封面。

- **🎨 自研 OKLCH 动态色彩引擎**  
  基于当前歌曲封面实时计算全局主题色调，智能适配明暗色彩，每首歌拥有专属界面氛围。

- **📜 精准逐字动态歌词**  
  自动匹配云端歌词资源，支持逐字高亮跟随，卡拉 OK 级沉浸式播放体验。

- **📱 完整原生系统级适配**  
  深度对接 Android MediaSession，完美支持锁屏播放控件、通知栏媒体卡片、蓝牙耳机线控操作。

- **☁️ 自定义云端歌单**  
  内置在线歌单拉取能力，支持自定义歌单源，灵活拓展在线曲库资源。

---

## 🚀 安装指南

1. 前往项目 **[Releases](https://github.com/Thaolga/QingXuan-Music/releases)** 页面。
2. 下载最新发布的 APK 安装包。
3. 安装后直接打开即可正常使用。
4. **推荐授权**：首次运行允许通知权限，可完整启用锁屏控件与后台播放能力。

---

## 🛠️ 技术架构

> 清旋音乐采用 **Hybrid 混合架构**，前端渲染界面 + 原生系统媒体服务支撑，兼顾高颜值 UI 与原生级播放稳定性。

- **UI 核心**：ES6+ 开发、自研 Huematrix OKLCH 色彩渲染引擎
- **本地存储**：IndexedDB 持久化曲库索引、歌词与封面缓存（音频文件直接读取本机路径，不存入数据库）
- **媒体能力**：标准 MediaSession 系统媒体会话接口
- **后台稳定**：依托系统前台服务保活，实现熄屏常驻、不易被系统回收

---

## 📄 软件声明

本项目 **保留所有权利 (All Rights Reserved)**。  
未经作者书面授权，**禁止二次修改、重新打包、逆向分发及任何商业用途**。

软件仅用于个人音乐试听体验，所有音乐、歌词资源归对应版权方所有，请勿用于侵权传播。

---

## 💡 项目亮点

轻量化体积、秒开启动、本地字体无延迟、动态全局换肤、原生级锁屏控件、持久化曲库，是一款干净、无广告、无冗余功能的纯粹音乐播放器。
