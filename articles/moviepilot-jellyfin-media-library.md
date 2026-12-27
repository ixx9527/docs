# MoviePilot + Jellyfin：夸克网盘影片刮削与海报墙

在 OpenList 挂载夸克网盘的基础上，增加 MoviePilot 自动刮削整理 + Jellyfin 海报墙展示，解决网盘视频文件名混乱、无元数据的问题。

> 本文是[《OpenList + Megatron：三星画境电视播放夸克网盘》](./openlist-megatron-samsung-frame.md)的扩展篇。原有的 OpenList + Megatron 链路不受影响，两套方案并行运行。

## 方案定位

| 链路 | 用途 | 适用场景 |
|------|------|----------|
| OpenList → Megatron | 直接浏览网盘文件并播放 | 快速看一个视频，不需要海报墙 |
| OpenList → MoviePilot → Jellyfin | 自动刮削、整理、海报墙展示 | 长期管理影视库，按海报墙选片 |

两条链路共享同一个 OpenList 实例，互不干扰。

本方案采用**「只刮削不搬运」**模式：视频文件留在网盘，NAS 只存储少量 NFO 元数据和字幕；播放时通过 302 直链从夸克 CDN 直达电视，不占 NAS 带宽和存储空间。

## 架构总览

```
夸克网盘
    │
    ▼
OpenList（WebDAV :5244，302 直链模式）
    │
    ├──▶ Megatron（原有链路，直接浏览播放）
    │
    └──▶ rclone 挂载 /mnt/quark
            │
            ├──▶ MoviePilot（新增，只刮削不搬运）
            │      ├─ 监控网盘目录
            │      ├─ 识别影片 → TMDB/豆瓣刮削
            │      ├─ NFO 写入 NAS 本地缓存（不搬运视频）
            │      └─ 自动下载字幕（可选）
            │
            └──▶ Jellyfin（新增，:8097）
                   ├─ 直接读取网盘挂载目录
                   ├─ 海报墙 + 元数据展示
                   └─ 302 直链：视频流量 夸克CDN → TV
                          │
                          ▼
                   三星画境 TV
                   ├─ 方案 A：Jellyfin Tizen 客户端（侧载，推荐）
                   └─ 方案 B：Megatron 连 DLNA（无需新装 App）
```

> **流量路径**：开启 302 后，视频播放流量从夸克 CDN 直达 TV，不经过 NAS。NAS 只处理元数据请求（海报、简介等小文件）。

## 前置条件

- OpenList 已部署并成功挂载夸克网盘（参见[前篇](./openlist-megatron-samsung-frame.md)）
- Synology NAS 已安装 Docker（群晖 Container Manager）
- NAS 有少量本地空间存放 NFO 元数据和字幕（视频留在网盘，不需要大的媒体存储空间）

## 第一步：OpenList 开启 302 直链

> **必须在部署 MoviePilot/Jellyfin 之前完成**，否则后续播放流量会全部经过 NAS 中转。

302 直链模式让视频流量**直接从夸克 CDN 到 TV**，绕过 NAS，大幅降低 NAS 带宽压力。

1. 登录 OpenList 管理后台 `http://<NAS-IP>:5244`。
2. 存储 → 编辑夸克网盘存储。
3. 找到 **WebDAV 策略** 或 **302 重定向** 选项。
4. 选择 **302 重定向模式**（或「直接链接」）。
5. 保存。

### 302 模式的限制

| 项目 | 说明 |
|------|------|
| 无法转码 | Jellyfin 拿不到实际文件，无法服务端转码 |
| 客户端必须支持直接播放 | TV 端必须原生支持视频编码格式 |
| 部分 CDN 可能限制 | 夸克 CDN 对 User-Agent 有检查，Jellyfin Tizen 客户端通常兼容 |

> 如果播放失败（黑屏或报错），说明该视频格式 TV 不支持，需要关闭 302 回退到中转模式，或换用其他播放设备。

## 第二步：rclone 挂载网盘目录

MoviePilot 和 Jellyfin 都需要以普通目录的方式读取网盘文件，用 rclone 把 OpenList 的 WebDAV 挂载到 NAS 本地路径 `/mnt/quark`。

先创建 rclone 远端（`rclone config` 新建，类型选 WebDAV）：

| 字段 | 值 |
|------|-----|
| 名称 | `openlist-webdav` |
| URL | `http://<NAS-IP>:5244/dav` |
| 用户名 / 密码 | OpenList 的账号密码 |

然后挂载：

```bash
rclone mount openlist-webdav:/dav/quark /mnt/quark \
  --allow-other \
  --vfs-cache-mode full \
  --vfs-cache-max-size 10G \
  --daemon
```

> **注意**：
> - `--allow-other` 需要 `/etc/fuse.conf` 中开启 `user_allow_other`，否则 Docker 容器内读不到挂载内容。
> - 挂载必须**先于容器启动**建立；容器启动时 `/mnt/quark` 还是空目录的话，媒体库会扫不到文件。rclone 重新挂载后需重启相关容器（或为 bind mount 配置 `rshared` 传播）。
> - 验证挂载正常：`ls /mnt/quark/` 能看到网盘文件。

群晖上安装 rclone 可通过 Docker 或 Entware。

> 备选：MoviePilot 的目录监控也支持直接添加 WebDAV 源（设置 → 目录 → 添加目录，类型选 WebDAV，填 OpenList 的 WebDAV 地址），但 Jellyfin 仍需要 rclone 挂载，推荐统一走 rclone。

## 第三步：部署 MoviePilot

在 NAS 上创建 `/volume1/docker/moviepilot/docker-compose.yml`：

```yaml
version: "3.8"
services:
  moviepilot:
    image: jxxghp/moviepilot:latest
    container_name: moviepilot
    ports:
      - "3000:3000"
    volumes:
      - /volume1/docker/moviepilot/config:/config
      - /volume1/docker/moviepilot/data:/data
      - /mnt/quark:/quark:ro          # rclone 挂载的夸克网盘（只读）
    environment:
      - PUID=0
      - PGID=0
      - TZ=Asia/Shanghai
      - SUPER_USER=admin              # 管理员用户名
    restart: unless-stopped
```

```bash
cd /volume1/docker/moviepilot
docker compose up -d
```

启动后访问 `http://<NAS-IP>:3000`。

MoviePilot 需要访问的两类目录：

| 目录 | 用途 | 挂载方式 |
|------|------|----------|
| `/quark`（rclone 挂载的网盘） | 读取网盘原始文件 | volume 挂载，只读 |
| `/config`、`/data`（NAS 本地） | 配置、NFO 缓存与字幕 | 直接 volume 挂载 |

## 第四步：配置刮削源

MoviePilot 启动后进入设置向导：

1. **TMDB API Key**：
   - 到 <https://www.themoviedb.org/settings/api> 申请（免费）。
   - 填入 MoviePilot 设置 → 基础设置 → TMDB API Key。
2. **豆瓣刮削（可选）**：
   - MoviePilot 内置豆瓣支持，但需要配置 Cookie 或代理。
   - 如果网络环境无法直接访问豆瓣，可跳过，TMDB 已足够。
3. **字幕下载**：
   - 设置 → 字幕 → 开启字幕下载。
   - 支持 OpenSubtitles、中文字幕库等。

## 第五步：配置目录监控与整理规则

### 监控目录

设置 → 目录 → 添加监控目录：

| 字段 | 值 |
|------|-----|
| 类型 | 下载目录（原始文件） |
| 路径 | 容器内网盘路径（如 `/quark/电影`） |
| 媒体类型 | 电影 / 电视剧 |

### 整理规则

设置 → 整理 → 文件整理规则：

**电影命名模板**：

```
{title} ({year})/{title} ({year}){-cd}{cd_index}.{ext}
```

效果：`阿凡达 (2009)/阿凡达 (2009).mkv`

**剧集命名模板**：

```
{title} ({year})/Season {season}/{title} - S{season}E{episode}.{ext}
```

效果：`绝命毒师 (2008)/Season 1/绝命毒师 - S01E01.mkv`

### 转移模式：只刮削不搬运

选择 **不转移** 模式——MoviePilot 只识别和刮削元数据，不搬运视频文件：

| 配置项 | 值 | 说明 |
|--------|-----|------|
| 转移模式 | 不转移 | 不移动、不复制视频文件 |
| NFO 写入 | 开启 | 元数据写入 NAS 本地缓存目录 |
| 字幕下载 | 开启（可选） | 下载到 NAS 本地字幕目录 |

> 此模式下 NAS 不占用视频存储空间，只存储少量 NFO 和字幕文件。

## 第六步：部署 Jellyfin（网盘影视专用实例）

NAS 上已有一个 Jellyfin 实例（端口 8096）用于个人视频。这里部署第二个独立实例，专门服务夸克网盘影视内容，两个实例完全隔离。

### 实例对照

| 实例 | 端口 | 用途 | 数据目录 |
|------|------|------|----------|
| 原有 Jellyfin | 8096 | 个人视频 | `/volume1/docker/jellyfin/` |
| 新增 Jellyfin | 8097 | 网盘影视（只刮削不搬运） | `/volume1/docker/jellyfin-movies/` |

### Docker Compose

> **只刮削不搬运架构**：Jellyfin 直接读取 rclone 挂载的网盘目录，视频文件不经过 NAS 本地存储。

```yaml
version: "3.8"
services:
  jellyfin-movies:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin-movies
    ports:
      - "8097:8096"
    volumes:
      - /volume1/docker/jellyfin-movies/config:/config
      - /volume1/docker/jellyfin-movies/cache:/cache
      - /mnt/quark:/media/quark:ro          # rclone 挂载的夸克网盘
      - /volume1/docker/moviepilot/data/nfo:/media/nfo:ro  # MoviePilot 刮削的 NFO（可选）
    environment:
      - TZ=Asia/Shanghai
    restart: unless-stopped
```

```bash
mkdir -p /volume1/docker/jellyfin-movies/config /volume1/docker/jellyfin-movies/cache
cd /volume1/docker/jellyfin-movies
docker compose up -d
```

启动后访问 `http://<NAS-IP>:8097`，完成初始设置向导。

### 配置媒体库

初始设置时添加媒体库：

| 库名 | 类型 | 路径 |
|------|------|------|
| 网盘电影 | 电影 | `/media/quark/电影` |
| 网盘剧集 | 节目 | `/media/quark/剧集` |

Jellyfin 扫描网盘目录结构，匹配 TMDB 元数据，下载海报和背景图。

### 302 模式下的 Jellyfin 配置要点

开启 302 直链后，Jellyfin 无法获取实际视频文件，以下配置必须注意：

| 配置项 | 设置 | 原因 |
|--------|------|------|
| 播放方式 | **直接播放（Direct Play）** | 302 模式下无法转码 |
| 转码 | **关闭** | 无实际文件可转码 |
| 硬件加速 | 不适用 | 302 模式不经过 NAS |
| 比特率限制 | 不限制 | 让客户端按原始码率请求 |

> 如果 Jellyfin 尝试转码会报错或黑屏——302 模式下服务端拿不到文件流，只能直接播放。

## 第七步：TV 端播放

两套方案并行，按需求选择：

| 方案 | 优势 | 劣势 | 适合场景 |
|------|------|------|----------|
| **方案 A：Jellyfin Tizen 客户端** | 海报墙、续播、字幕选择、硬件解码 | 需要侧载安装 | 长期使用，追求完整体验 |
| **方案 B：Megatron 连 DLNA** | 无需新装 App，Megatron 已有 | DLNA 界面无海报墙 | 快速看片，不想折腾 |

### 方案 A：Jellyfin Tizen 客户端（推荐）

通过 Apps2Samsung 侧载安装 Jellyfin Tizen 版，完整支持海报墙、剧集分集、播放进度同步、字幕选择和硬件解码。

详细安装步骤参见[《Jellyfin Tizen 侧载指南》](./jellyfin-tizen-sideloading.md)。

安装后打开 Jellyfin，输入服务器地址 `http://<NAS-IP>:8097`，登录即可。

### 方案 B：Megatron 连 DLNA

Jellyfin 内置 DLNA 服务器（默认开启），已安装的 Megatron 可直接浏览：

1. 确保 Jellyfin 设置 → DLNA → 启用 DLNA。
2. 在 Megatron 中添加 DLNA 服务器。
3. 浏览并播放。

无需额外安装 App，但 DLNA 界面较简陋，无海报墙和元数据展示。

## 与现有方案的关系

- **OpenList**：两套方案共享，不需要部署第二个实例。
- **Megatron**：继续可用，既能直连 OpenList 也能通过 DLNA 访问 Jellyfin。
- **MoviePilot**：独立服务，不影响 OpenList 的 WebDAV 输出。
- **Jellyfin**：独立服务，只读取网盘挂载目录。
- **视频流量**：始终走 夸克 CDN → TV 的 302 直链，NAS 只处理元数据。

## 常见问题

### MoviePilot 无法识别网盘文件

- 确认 rclone 挂载正常：`ls /mnt/quark/` 能看到文件。
- 确认容器内也能看到：`docker exec moviepilot ls /quark/`（看不到时检查 `--allow-other` 与挂载顺序，见第二步）。
- 检查 MoviePilot 目录监控是否指向正确的容器内路径。
- 部分网盘驱动不支持列出大目录，尝试在 OpenList 中分页设置调大。

### Jellyfin 刮削失败

- 检查 TMDB API Key 是否正确配置。
- 确认 NAS 能访问 api.themoviedb.org（可能需要代理）。
- 如果文件名已被 MoviePilot 规范化，Jellyfin 应能直接匹配。

### 播放卡顿

- 302 模式下流量路径：夸克 CDN → TV，NAS 不参与视频传输。
- 卡顿原因通常是**电视网络带宽不足**或**夸克 CDN 限速**。
- 确认电视使用有线连接或 5GHz Wi-Fi。
- 如果持续卡顿，检查 OpenList 是否正确配置了 302 模式（可能回退到中转模式）。

### Jellyfin Tizen 客户端安装失败

- 确认电视开发者模式已开启。
- 部分老款 Tizen 电视可能不兼容最新版 Jellyfin 客户端。
- 降级到 DLNA 方案（方案 B）作为替代。