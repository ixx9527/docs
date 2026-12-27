# OpenList + Megatron：三星画境电视播放夸克网盘

通过 OpenList 挂载夸克网盘，暴露 WebDAV 接口；三星画境（The Frame）侧载 Megatron 播放器，通过 WebDAV 浏览并播放网盘视频。

> 想要海报墙、自动刮削和续播进度？见扩展篇[《MoviePilot + Jellyfin：夸克网盘影片刮削与海报墙》](./moviepilot-jellyfin-media-library.md)，两套方案共享同一个 OpenList，并行运行。

## 方案概览

```
夸克网盘 ──(扫码授权)──▶ OpenList（NAS / 电脑 / 小主机）
                              │
                              ├─ WebDAV :5244
                              │
                              ▼
                     同一局域网
                              │
                              ▼
                     三星画境 TV
                  （Megatron 侧载）
```

**核心组件**：

| 组件 | 作用 | 备注 |
|------|------|------|
| OpenList | 挂载夸克网盘，提供 WebDAV 接口 | AList 分支，Docker 部署 |
| Megatron | Tizen TV 端播放器，支持 WebDAV | 通过 Apps2Samsung 侧载 |
| Apps2Samsung | 三星电视侧载工具 | 需要电视开启开发者模式 |

**前置条件**：

- 一台**长期开机**的设备（NAS、小主机、电脑均可），与电视在同一局域网
- 手机上已安装夸克 App（用于扫码登录）
- 三星账号（首次侧载 Megatron 时需要）

## 第一步：退出画框模式

三星画境默认运行 Art Mode（画框模式），此时无法操作任何应用。

1. 按遥控器 **Home** 键退出画框模式，进入正常电视界面。
2. 如果遥控器无 Home 键，进入 **设置 → 常规 → 画框模式**，手动关闭。

> 后续每次使用电视前，如果电视处于画框模式，都需要先按 Home 退出。

## 第二步：部署 OpenList 并挂载夸克

### Docker Compose 部署（推荐）

> **v4.1.0+ 权限变更**：OpenList 容器不再以 root 运行，启动前必须确保 data 目录有正确的读写权限，否则会反复报 `Current user does not have write and/or execute permissions for the ./data directory` 并退出。

```bash
# 1. 创建项目目录
mkdir -p /volume1/docker/openlist
cd /volume1/docker/openlist

# 2. 创建 docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: "3.8"
services:
  openlist:
    image: openlistteam/openlist:latest
    container_name: openlist
    ports:
      - "5244:5244"
    volumes:
      - ./data:/opt/openlist/data
    environment:
      - PUID=0
      - PGID=0
    restart: unless-stopped
EOF

# 3. 启动
docker compose up -d
```

> 使用 Container Manager 的项目功能管理时，直接在 `/volume1/docker/openlist` 目录下操作即可。PUID/PGID 设为 0 以 root 运行，避免 v4.1.0+ 的目录权限问题。

数据卷路径示例：

| 设备 | 推荐路径 |
|------|----------|
| Synology NAS | `/volume1/docker/openlist/data` |
| macOS | `~/openlist/data` |
| Linux 小主机 | `/opt/openlist/data` |
| Windows | `C:\openlist\data` |

### 无 Docker 部署

直接下载 OpenList 二进制文件运行，效果相同。参考 OpenList 官方文档获取对应平台的版本。

### 配置挂载

启动后浏览器访问 `http://<服务器IP>:5244`，进入管理后台。

1. **修改默认 admin 密码**：设置 → 用户 → 编辑 admin。
2. **添加存储**：存储 → 添加：
   - 驱动：选择 **夸克（Quark）** 或 **夸克TV（QuarkTV）**（见下方对比）。
   - 挂载路径：填写 `/quark`（后续 WebDAV 路径会用到）。
   - **WebDAV 策略**：选择 **302 重定向**（推荐，视频流量从夸克 CDN 直达电视，不经过 NAS）。
   - 其余字段保持默认。

#### 夸克驱动对比

| 项目 | 夸克（Quark） | 夸克TV（QuarkTV） |
|------|---------------|-------------------|
| 登录方式 | 手动填 Cookie | 扫码登录 |
| Cookie 有效期 | 约 30 天，需手动更新 | 自动续期 |
| 设备数限制 | 不占用设备名额 | 占用 1 个设备名额（免费版上限 2–3 台） |
| 推荐场景 | 设备名额紧张 | 设备名额充裕 |

#### 夸克驱动：Cookie 获取

1. 电脑浏览器打开 `https://pan.quark.cn` 并登录。
2. 按 **F12** → Console → 输入 `document.cookie` 回车。
3. 复制输出的完整字符串，粘贴到 Cookie 字段。
4. Cookie 有效期约 30 天，过期后需重新获取。

#### 夸克TV 驱动：扫码登录

1. 保存配置后，返回列表点击该存储条目。
2. 出现二维码，用手机夸克 App 扫码确认。
3. 如提示「设备数超限」，需到夸克 App → 设置 → 设备管理中清理旧设备（每周限 1 次）。

3. **配置 WebDAV 用户**：设置 → 用户 → 编辑 admin（或新建专用用户）：
   - 开启 **WebDAV 读取** 权限（播放视频只需读取）。
   - 设置一个强密码。

> **302 模式说明**：开启后视频播放流量从夸克 CDN 直达电视，NAS 只做元数据中转，大幅降低带宽压力。部分情况下（如 CDN 对 TV 端 User-Agent 不兼容）可能自动回退到中转模式。

### 记录 WebDAV 连接信息

| 字段 | 值 |
|------|-----|
| 地址 | `http://<服务器IP>:5244/dav` |
| 用户名 | OpenList 的登录账号（如 admin） |
| 密码 | OpenList 的登录密码 |

## 第三步：三星画境开启开发者模式

1. 按 **Home** 键进入正常电视界面。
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

## 第四步：侧载安装 Megatron

### 安装 Apps2Samsung

从官网下载对应平台版本：

- 官网：<https://apps2samsung.com/>
- 支持平台：Windows / macOS / Android / Linux

### 安装 Megatron

1. 打开 Apps2Samsung，它会自动发现局域网内已开启开发者模式的电视。
2. **首次使用**需要登录三星账号（用于生成签名证书，之后不再需要）。
3. 安装方式二选一：
   - **应用内搜索**：在 Apps2Samsung 应用列表中搜索 **Megatron**，直接点击安装。
   - **手动安装**：从 GitHub 下载最新 `.wgt` 包后导入：
     <https://github.com/Megatro-nn/megatron-tizen-tv/releases>
4. 安装完成后，电视应用列表中出现 Megatron 图标。

> 同一套开发者模式 + Apps2Samsung 流程也适用于侧载 Jellyfin 客户端，见[《Jellyfin Tizen 侧载指南》](./jellyfin-tizen-sideloading.md)。

## 第五步：在 Megatron 中配置夸克网盘

1. 打开 Megatron。
2. 进入 **Servers** → 添加 → 选择 **WebDAV**。
3. 填写连接信息：

| 字段 | 值 | 说明 |
|------|-----|------|
| Name | 夸克网盘 | 自定义显示名称 |
| Host | `<服务器IP>` | OpenList 所在设备的局域网 IP |
| Port | `5244` | OpenList 默认端口 |
| Path | `/dav/quark` | `/dav` + 挂载路径 `/quark` |
| Username | admin | OpenList 用户名 |
| Password | •••••• | OpenList 密码 |
| HTTPS | 关闭 | 局域网内无需加密 |

4. 保存后进入文件夹浏览，选择视频即可播放。

## 播放优化

### 画质与格式

- Megatron 支持常见视频格式（H.264/H.265/MP4/MKV）和字幕（SRT/ASS）。
- 302 模式下视频直接播放，不经过 NAS 转码——如果某个视频黑屏或报错，说明电视硬件不支持该编码格式。
- 遇到无法播放时，优先检查视频编码格式是否在三星电视支持范围内。

## 常见问题排查

### Apps2Samsung 找不到电视

- 确认电视和电脑/手机在**同一局域网**（同一子网）。
- 确认电视开发者模式已开启且已重启。
- 检查 Host PC IP 是否填写正确。
- 尝试关闭电脑/手机的防火墙。

### OpenList 扫码登录失败

- 确认手机夸克 App 已更新到最新版本。
- 确认手机和 OpenList 服务器都能正常访问互联网。
- 尝试刷新二维码重新扫描。

### Megatron 播放卡顿

- 302 模式下流量路径：夸克 CDN → TV，NAS 不参与视频传输。
- 卡顿通常是**电视网络带宽不足**或**夸克 CDN 限速**——确认电视使用有线连接或 5GHz Wi-Fi。
- 如果持续卡顿，检查 OpenList 是否正确配置了 302 模式（可能回退到中转模式）。
- 在 Megatron 设置中检查是否启用了硬件加速（AVPlay）。

### 侧载应用被自动卸载

- 开发者模式被关闭了。重新按第三步开启，并确保一直保持开启状态。

### 视频无法播放

- 检查视频格式是否在三星电视硬件解码支持范围内。
- 尝试换一个视频文件，排除单个文件损坏。
- 在 Megatron 中查看是否有错误提示。

## 安全提醒

- OpenList 暴露在局域网中，**务必设置强密码**，不要使用默认密码。
- **不要将 OpenList 端口（5244）开放到公网**，仅限局域网访问。
- 如果路由器支持，可以为 OpenList 服务器设置固定 IP 或 DHCP 保留，避免 IP 变动导致连接失败。