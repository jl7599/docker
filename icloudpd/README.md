# iCloud Photos Downloader - Docker Compose 部署

通过 Docker Compose 一键部署 [boredazfcuk/icloudpd](https://github.com/boredazfcuk/docker-icloudpd)，自动同步 iCloud 照片到本地存储。

## 特性说明

本项目使用 `boredazfcuk/icloudpd` 镜像，该镜像基于 Alpine Linux：
- **安全认证**：使用系统 keyring 安全存储密码。
- **命令行初始化**：提供专属的初始化脚本进行密码和 MFA 验证。
- **配置文件驱动**：首次启动后会生成 `config/icloudpd.conf`，方便进行高级配置。
- **通知推送**：支持 Telegram, Pushover, WebHook, DingTalk, 企业微信等多种通知。
- **格式转换**：支持将下载的 HEIC 自动转换为 JPG。
- **安全挂载保护**：需要创建 `.mounted` 标识文件以防止未挂载时数据写入容器内部导致磁盘打满。

> **注意：** 此容器**不支持** Apple 的高级数据保护 (ADP)。如果开启了 ADP，请禁用后再使用。

## 快速开始

### 1. 配置文件与目录准备

```bash
# 1. 复制环境变量配置文件并根据需要修改 (至少填入 APPLE_ID)
cp .env.example .env
vi .env

# 2. 创建照片存储目录并创建 failsafe 保护文件（必须步骤！）
# 容器会检查 .mounted 文件是否存在，不存在则拒绝下载。
mkdir -p ./photos
touch ./photos/.mounted
```

### 2. 启动服务

```bash
docker compose up -d
```

### 3. 账号认证与初始化（必须步骤）

首次运行，容器启动后必须进入容器内部初始化密码和两步验证（MFA）：

```bash
docker exec -it icloudpd sync-icloud.sh --Initialise
```

按照提示操作：
1. 提示登录时，选择保存 iCloud 密码到容器的 Keyring。
2. 触发两步验证 (MFA) 后，Apple 设备会弹出登录请求，允许后在终端输入 6 位验证码。
3. 验证成功后，MFA Cookie 将保存在 `config/` 目录中并生效。

## 配置说明

虽然我们在 `docker-compose.yml` 和 `.env` 中提供了一些基础环境变量，但**作者强烈建议**将高级配置写在独立的配置文件中。
容器首次启动后，会自动在配置目录下生成 `/config/icloudpd.conf`。

如果需要修改高级配置（例如跳过视频、下载特定相册等），请直接编辑该文件：

```bash
vi ./config/icloudpd.conf
```
修改完成后，重启容器生效：
```bash
docker compose restart
```

### 常用高级配置（在 `icloudpd.conf` 中修改）

- `skip_videos=true`：跳过视频下载
- `skip_live_photos=true`：跳过实况照片下载
- `auto_delete=true`：同步删除（iCloud 中删除的照片，本地也将被放入 "Recently Deleted" 目录）
- `photo_album="相册名"`：仅下载特定相册
- `notification_type=Telegram`：设置通知方式

完整配置项列表请参考官方 [CONFIGURATION.md](https://github.com/boredazfcuk/docker-icloudpd/blob/master/CONFIGURATION.md)。

## 运维命令

```bash
# 查看实时日志
docker compose logs -f

# 停止服务
docker compose down

# 手动触发 Cookie 重新认证（当旧 Cookie 过期时）
docker exec -it icloudpd reauth.sh

# 强制立即触发一次同步
docker exec -it icloudpd sync-icloud.sh
```

## 中国大陆用户

iCloud.com 在中国大陆部分地区可能不稳定。如果遇到连接问题，可以在 `icloudpd.conf` 中开启大陆服务器支持：

```ini
icloud_china=true
auth_china=true
```
*(你也可以在首次启动前在 `.env` 中设置 `ICLOUD_CHINA=true`，它会被自动写入配置)*

## 目录结构

```text
icloudpd/
├── docker-compose.yml    # Compose 编排文件
├── .env.example          # 环境变量模板
├── .env                  # 实际配置（需自行创建）
├── config/               # 存放认证 Cookie 和配置文件 (自动创建)
│   └── icloudpd.conf     # 高级配置文件
└── photos/               # 照片存储
    ├── .mounted          # Failsafe 挂载校验文件（必须手动创建！）
    └── 2026/             # 下载的照片按日期自动分拣
```

## 常见问题

**Q: 日志提示 "Keyring file does not exist" 或 "Cookie does not exist"**
A: 这是正常的首次运行提示，说明你还没有进行初始化。请运行 `docker exec -it icloudpd sync-icloud.sh --Initialise` 命令。

**Q: 日志出现 `Download path is not set properly in config` 或 `su: unknown user user`？**
A: 先确认你使用的是当前仓库里的 `docker-compose.yml`（已包含 `download_path` 环境变量）。然后执行：
`docker compose down && docker compose up -d`，再检查 `config/icloudpd.conf` 中 `download_path` 是否为 `/home/user/iCloud`（或你配置的用户路径）。

**Q: 同步完全没有启动，也没有报错？**
A: 请检查你的照片目录中是否包含 `.mounted` 文件。这是用于保护宿主机磁盘的机制。如果文件不存在，脚本会自动跳过同步。（运行 `touch ./photos/.mounted` 可解决）

**Q: Web UI 端口是多少？**
A: 该镜像不包含 Web UI。所有的配置和验证都在命令行通过终端完成，或者通过 Telegram Bot 配置后进行远程验证。
