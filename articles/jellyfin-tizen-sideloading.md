# Jellyfin Tizen 侧载指南：三星画境安装 Jellyfin 客户端

三星画境（The Frame）运行 Tizen 系统，应用商店不提供 Jellyfin 客户端。通过开发者模式 + Apps2Samsung 侧载安装。

> 本文适用于已有 Jellyfin 服务器、需要在三星电视上安装客户端的场景。Jellyfin 服务器部署参见[《MoviePilot + Jellyfin：夸克网盘影片刮削与海报墙》](./moviepilot-jellyfin-media-library.md)；开发者模式与 Apps2Samsung 的完整说明也见[《OpenList + Megatron：三星画境电视播放夸克网盘》](./openlist-megatron-samsung-frame.md)第三、四步。

## 前置条件

| 项目 | 要求 |
|------|------|
| 电视 | 三星 Tizen TV（画境 The Frame 或其他型号） |
| 网络 | 电视与电脑/手机在同一局域网 |
| 三星账号 | 首次侧载时需要（生成签名证书） |
| 开发者模式 | 需要开启并保持开启 |
| 侧载工具 | Apps2Samsung（Windows / macOS / Android / Linux） |

## 第一步：开启电视开发者模式

1. 按遥控器 **Home** 键进入正常电视界面（如果处于画框模式，必须先退出）。
2. 进入 **Apps**（应用）。
3. 输入开发者模式密码 **12345**：
   - **有数字键的遥控器**：依次按 **1 → 2 → 3 → 4 → 5**。
   - **极简遥控器（无数字键）**：用 **SmartThings App** 或 **USB 键盘**——
     - SmartThings：手机装三星 SmartThings App → 添加电视 → 遥控器模式 → 屏幕键盘有完整数字键。
     - USB 键盘：插电视 USB 口，直接在 Apps 界面按 **12345**。
4. 出现开发者模式界面后：
   - 打开 **Developer Mode** 开关。
   - **Host PC IP**：填写运行 Apps2Samsung 的设备 IP（电脑或手机）。
5. **重启电视**（必须重启，否则不生效）。

> 开发者模式必须**一直保持开启**。关闭后侧载的应用会被系统自动卸载。

## 第二步：安装 Apps2Samsung

从官网下载对应平台版本：

- 官网：<https://apps2samsung.com/>
- 支持平台：Windows / macOS / Android / Linux

安装并打开 Apps2Samsung，它会自动发现局域网内已开启开发者模式的电视。

首次使用需要登录三星账号（用于生成签名证书，之后不再需要）。

## 第三步：安装 Jellyfin

两种方式：

### 方式 A：Apps2Samsung 应用内搜索安装

1. 在 Apps2Samsung 应用列表中搜索 **Jellyfin**。
2. 找到 **Jellyfin for Tizen** 或 **Jellyfin Samsung TV**。
3. 点击安装，等待完成。

### 方式 B：手动下载 .wgt 安装

如果应用内搜索不到，可以手动下载安装包：

1. 访问 Jellyfin Tizen 构建页面：
   <https://github.com/jellyfin/jellyfin-tizen/releases>
2. 下载最新的 `.wgt` 文件。
3. 在 Apps2Samsung 中选择「Install from file」，导入 `.wgt` 文件。
4. 等待安装完成。

安装完成后，电视应用列表中出现 Jellyfin 图标。

## 第四步：连接 Jellyfin 服务器

1. 打开电视上的 Jellyfin 应用。
2. 输入 Jellyfin 服务器地址：
   - 网盘影视库：`http://<NAS-IP>:8097`
   - 个人视频库：`http://<NAS-IP>:8096`
3. 输入用户名和密码登录。
4. 进入海报墙，选择影片即可播放。

## 功能说明

| 功能 | 支持情况 |
|------|----------|
| 海报墙浏览 | 支持 |
| 影片详情 / 演员 / 简介 | 支持 |
| 剧集分集浏览 | 支持 |
| 播放进度同步 | 支持（多设备续播） |
| 字幕选择 | 支持 |
| 硬件解码 | 支持（Tizen 原生 AVPlay） |
| 画中画 | 取决于电视型号 |
| 语音遥控 | 部分支持（取决于遥控器型号） |

## 常见问题

### 应用安装后打不开

- 确认开发者模式仍处于开启状态。
- 重启电视后再试。
- 检查 Jellyfin 版本是否与 Tizen 版本兼容（Tizen 5.0+ 推荐）。

### 连接服务器失败

- 确认电视和 NAS 在同一局域网。
- 确认 Jellyfin 服务器正在运行：浏览器访问 `http://<NAS-IP>:8097`（网盘影视）或 `http://<NAS-IP>:8096`（个人视频）验证。
- 检查 Jellyfin 服务器设置 → 网络 → 确认允许远程连接（局域网内默认允许）。
- 如果 NAS 有防火墙，确保对应端口（8096 / 8097）未被拦截。

### 播放卡顿或黑屏

- 检查视频编码格式是否在电视硬件解码范围内（H.264/H.265 通常支持）。
- 部分高码率 4K 原盘可能超出电视解码能力。本地媒体库可以靠 Jellyfin 服务端转码解决（需要足够 CPU 性能，或 Intel QSV / NVIDIA NVENC 硬件转码）。
- **网盘影视库（8097）走 302 直链时无法转码**——服务端拿不到文件流，只能换电视支持的格式，或关闭 302 回退到中转模式（见[扩展篇第一步](./moviepilot-jellyfin-media-library.md)）。

### 应用被自动卸载

- 开发者模式被关闭了。重新按第一步开启，并确保一直保持开启。
- 电视固件更新有时会重置开发者模式，更新后需重新检查。

### Apps2Samsung 找不到电视

- 确认电视和电脑/手机在同一局域网（同一子网）。
- 确认电视开发者模式已开启且已重启。
- 检查 Host PC IP 是否填写正确。
- 尝试关闭电脑的防火墙。