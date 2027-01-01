# Remark42（社区打包版）— TerraMaster TOS 7 Docker 应用

> **非官方声明**：本应用（App ID: `lfy-remark42`，发布者：`LFY`）由第三方开发者基于开源项目 **Remark42（MIT）** 打包适配 TerraMaster TOS 7，**非官方出品**（Unofficial third-party package based on the open-source Remark42 project, MIT License）。
>
> - 上游开源仓库：<https://github.com/umputun/remark42>（MIT License）
> - 上游官方文档：<https://remark42.com/docs/getting-started/installation/>
> - 官方容器镜像：`umputun/remark42:v1.19.0`（Docker Hub，支持 `linux/amd64` 与 `linux/arm64`，内置非 root 用户 `app` `1001:1001`）
> - **原样分发声明**：本打包工程仅原样引用上游 Docker Hub 官方镜像 `umputun/remark42:v1.19.0`，**未对上游源码或镜像内容进行任何修改、重新编译或二次封装**。`config.ini` 中 `version` 按 TOS 7 §4.2.1 纯数字版本号规范填写为 `1.19.0`（镜像标签中的 `v` 前缀遵循上游 Docker Hub 发布命名 `v1.19.0`）。

## 简介

Remark42 是一款轻量级、注重隐私、无追踪广告的自托管评论引擎，内置嵌入式 BoltDB 数据库，可轻松嵌入个人博客、文档站与静态网站，所有评论与备份均保存在您的本地 TerraMaster NAS 中：

- 支持多认证方式登录：GitHub / Google / Twitter / Microsoft / Patreon 等 OAuth、邮件免密登录、Telegram 与可选匿名评论
- 支持 Markdown 语法、嵌套回复、图片上传与代理、链接预审核（`PREMODERATION=links`）与管理员内容审核
- 内置嵌入式 BoltDB 存储与每日自动 gzip JSON 备份（默认自动保留最近 10 份）
- 单容器轻量运行，无外部数据库依赖，启动过程完全支持离线运行

## 非 root 与离线启动架构设计

本包严格遵循 TerraMaster TOS 7 非 root 安全规范与离线就绪要求，选用 **`umputun/remark42:v1.19.0` + `user: "1001:1001"`**：

1. **为何必须使用 `user: "1001:1001"`（而非 `1000:1000`）**：
   - 上游镜像基于 `umputun/baseimage:app-v1.21.4`（Alpine），内置非 root 用户 `app:app`（UID/GID `1001:1001`），并将 `/srv`、`/srv/init.sh` 与 `/srv/web/*` 全部归属为 `1001:1001`。
   - 启动阶段 `/init.sh`（运行于 `dumb-init` 下）检测到 `uid != 0` 时自动跳过全部 root 权限分支，随后执行 `/srv/init.sh` 对 `/srv/web/*.{html,js,mjs}` 执行 `sed -i` 注入 `REMARK_URL`；若改用 `1000:1000` 将在 `chmod +x /srv/init.sh` 和 `sed -i` 步骤触发 `Permission denied`。
   - 使用 `1001:1001` 时，TOS 7 安装阶段按 §9.6.1 自动对 `./data`（`/Volume<N>/DockerAppData/lfy-remark42/data`）执行 `chown` 至 `1001`，全部启动脚本与 `/srv/remark42 server` 均以最小权限顺畅运行。
2. **100% 离线启动保障**：
   - 默认启用嵌入式 BoltDB（`/srv/var/remark.db`）、本地文件系统备份（`/srv/var/backup/`）、本地头像与图片存储（`/srv/var/avatars/`、`/srv/var/pictures/`）、内存 LRU 缓存（`CACHE_TYPE=mem`）、`SSL_TYPE=none` 与 `AUTH_ANON=true`，**启动过程不依赖任何外部网络请求**，直接监听非特权容器端口 `8080`（宿主机映射 `18442:8080`）。

## 安装要求与步骤

### 运行前提

- TerraMaster **TOS 7.0 及以上**（支持 `x86_64` 与 `aarch64` 双架构）
- 已从 TOS 应用中心安装并启用 **DockerEngine**

### 安装方式

1. 在 TOS 应用中心搜索 **Remark42（社区打包版）** 点击安装（或通过开发者工具加载对应架构的发布包 `lfy-remark42-x86_64.tar.gz` / `lfy-remark42-aarch64.tar.gz`）。
2. 系统将自动拉取 Docker Hub 官方镜像 `umputun/remark42:v1.19.0`、创建 `./data` 目录并将属主设置为 `1001:1001`，随后启动容器并自动生成随机签名密钥 `SECRET`。
3. **升级说明**：当前 TOS 7 平台的 Docker 应用不支持在线原地升级；升级版本时请先卸载旧版本（**切勿勾选“同时删除数据”**），再安装新版本，原有数据目录 `/Volume<N>/DockerAppData/lfy-remark42/data`（含 `remark.db`、`.secret` 与自动备份）将自动保留。

> **发布提示（开发者，遵循 TOS 7 §15.2 规范）**：提交至 TerraMaster 开发者平台时，打包仓库必须为 **GitHub/Gitee 公开仓库**；请将构建产物 `lfy-remark42-x86_64.tar.gz` 与 `lfy-remark42-aarch64.tar.gz` 上传至仓库的 **Releases** 资产中（**切勿将 `.tar.gz` 提交到仓库根目录**），且单一 Release 中勿混放 `.deb` 与 `.tar.gz` 格式，并确保已发布的 Release 资产长期可用。

## SECRET 自动生成与首次使用指南

### 1. 零硬编码 `SECRET` 原子初始化

- 本打包配置与发布归档中**不包含任何硬编码密码或固定 `SECRET`**。
- 保留上游默认 `ENTRYPOINT ["/init.sh"]`（维持 `dumb-init` 信号回收与 `/srv/init.sh` 前端 URL 注入），在 `command:` 包装器中完成原子首次密钥引导：
  - 若用户未手动设置 `SECRET` 环境变量且 `/srv/var/.secret` 不存在，容器在 `umask 077`（权限 `0600`）下从 `/dev/urandom` 生成 256-bit（64 位十六进制）随机密钥，先写入 `/srv/var/.secret.tmp` 再原子重命名为 `/srv/var/.secret`（宿主机 `/Volume<N>/DockerAppData/lfy-remark42/data/.secret`）。
  - 若用户已在 TOS 容器环境变量中显式配置自定义 `SECRET`，则优先使用用户提供的值；Remark42 启动解析完参数后会立即调用 `clearSecretEnv()` 清除环境变量，且绝不向日志输出密钥内容。

### 2. HTTP 路由与内置演示界面说明（重要）

- **内置交互演示界面（`/web/`）**：请访问 **`http://<您的NAS局域网IP>:18442/web/`**（含实时评论框、最新评论列表与计数微件，支持浅色/深色主题切换；`GET /web` 会 `301` 跳转至 `/web/`）。
- **根路径 `/` 说明**：按 Remark42 上游设计，根路径 `GET /` 未绑定处理器，直接访问 `http://<您的NAS局域网IP>:18442/` 返回 `404 page not found` 属正常行为，请补全路径 `/web/` 访问内置演示页面。
- **健康探测路径**：`GET /ping`（及 `/api/v1/ping`）返回 `200 OK` 纯文本 `pong`。
- **认证与桌面权限**：本应用采用端口映射模式与 Remark42 独立认证体系；非管理员 TOS 用户需经 NAS 管理员授权后方可在桌面看到应用入口。

### 3. 生产环境与公网部署配置

1. **配置 HTTPS 反向代理**：通过 TOS 反向代理或 Nginx / Caddy / Traefik 将您的公开域名（如 `https://comments.yourdomain.com`）反代至 `http://<您的NAS局域网IP>:18442`，透传 `Host`、`X-Real-IP`、`X-Forwarded-For` 与 `X-Forwarded-Proto`。
2. **在 TOS 容器环境变量中更新站点参数**：
   - `REMARK_URL=https://comments.yourdomain.com`（替换默认 `http://127.0.0.1:18442`）
   - `SITE=your-site-id`（替换默认 `remark`，与您网站嵌入代码中的 `site_id` 一致）
3. **配置认证提供方与管理员**：
   - 按上游文档配置 OAuth（如 GitHub、Google）、邮件登录（`AUTH_EMAIL_ENABLE=true` + `SMTP_*`）或 Telegram 认证，并设置 `ADMIN_SHARED_ID=<管理员用户ID>`。参考：<https://remark42.com/docs/configuration/authorization/>。
   - **关于 `AUTH_ANON`**：默认 `AUTH_ANON=true` 方便您在离线/局域网环境中零凭据立即测试 `/web/` 评论功能（匿名用户无法上传图片、默认不能投票、永不具备管理员权限，且上游默认开启 `PREMODERATION=links`）。在公网正式上线前，建议配置好 OAuth/邮件登录后按需将 **`AUTH_ANON=false`** 以关闭匿名评论。
4. **数据备份**：Remark42 默认每天自动向 `data/backup/` 导出 gzip 压缩 JSON 备份（最多保留 10 份）；仍建议定期整目录备份 `/Volume<N>/DockerAppData/lfy-remark42/data`（尤其保留 `.secret` 与 `remark.db`）。

## 端口说明

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|---|---|---|---|
| `18442` | `8080` | TCP (HTTP) | Remark42 评论 API、嵌入静态脚本、`/web/` 交互演示界面与 `/ping` 健康检查入口（公网部署请前置 HTTPS 反向代理） |

## 数据目录与权限声明（TOS 7 §10.8）

| 权限项 | 说明与用途 |
|---|---|
| 网络：端口 `18442` | 提供 Remark42 HTTP 服务（桥接网络端口映射 `18442:8080`，未使用 `network_mode: host`） |
| 文件系统：`/Volume<N>/DockerAppData/lfy-remark42/data` | 挂载至容器内 `/srv/var`（`./data:/srv/var`），持久化保存随机 `.secret`、BoltDB 数据库、自动备份、用户头像与评论图片 |
| 用户：`lfy-remark42`（TOS 平台用户）/ `1001:1001`（容器内置非 root `app:app` UID:GID） | 非 root 最小权限运行，未启用 `privileged` 特权模式；TOS 7 安装阶段自动将 `./data` 属主设置为 `1001:1001` |
| 共享文件夹：无（`None`） | Docker 应用不创建也不挂载任何 TNAS 共享文件夹 |

## 运行时文件清单（TOS 7 §12.9.6）

所有持久化运行时文件均严格写入 `/Volume<N>/DockerAppData/lfy-remark42/data`（容器内 `/srv/var`），不向宿主机 `/tmp`、`/etc`、`/usr` 等系统目录写入文件：

| 路径（相对 `/Volume<N>/DockerAppData/lfy-remark42/data/`，除非特别注明） | 用途 | 格式 | 创建时机 | 增长与轮转策略 | 生命周期 |
|---|---|---|---|---|---|
| `.secret` | 首次启动自动生成的 256-bit（64 位十六进制）JWT/HMAC 签名密钥（模式 `0600`） | 文本密钥 | 首次启动且未指定 `SECRET` 环境变量时创建 | 固定 64 字节（请妥善保管并纳入备份） | 持久化：重启与重装均保留 |
| `.secret.tmp` | 首次启动生成随机密钥时的瞬态暂存文件 | 文本密钥 | 仅在首次生成 `.secret` 时瞬间创建 | 写入完成后立即原子重命名为 `.secret` | 瞬态临时文件 |
| `remark.db`（或 `<SITE>.db`） | Remark42 嵌入式 BoltDB 主数据库（评论、用户与审核状态） | BoltDB 二进制 | 首次启动自动创建 | 随评论量增长，建议定期备份 | 持久化：重启与重装均保留 |
| `backup/backup-<SITE>-YYYYMMDD.gz`（及瞬态 `.tmp`） | 每日自动导出的评论全量压缩备份 | Gzip JSON | 首次启动及每 24 小时自动创建 | 自动轮转，默认最多保留 10 份（`MAX_BACKUP_FILES=10`） | 持久化：自动轮转清理 |
| `avatars/` | 本地存储的用户头像与 Identicon 图标 | 图片文件 | 首次启动创建，用户登录/评论时写入 | 随用户数缓慢增长 | 持久化：重启与重装均保留 |
| `pictures/` | 评论中上传或代理缓存的图片（按 100 分区子目录组织） | 图片文件 | 首次启动创建，上传图片时写入 | 随图片上传增长，受单文件大小与数量策略约束 | 持久化：重启与重装均保留 |
| `pictures.staging/` | 评论 5 分钟可编辑窗口期内的图片临时暂存目录 | 图片文件 | 用户上传评论图片时创建 | 编辑窗口结束或保存后自动转正/清理 | 临时运行时文件 |
| `acme/`（可选） | ACME 自动证书缓存目录 | 证书缓存 | 仅当用户手动启用 `SSL_TYPE=auto` 时创建 | < 5 MB | 持久化（按需启用） |
| 容器内部临时路径：`/tmp/remark42-*` | 管理员执行数据导入/转换时的短暂临时文件 | 临时文件 | 仅在导入/转换操作期间在容器层内创建 | 操作结束后自动删除（不写入宿主机 `/tmp`） | 瞬态临时文件 |
| 容器标准输出日志（Docker 日志驱动托管） | 服务启动、HTTP 请求与运行日志（默认输出至 stdout/stderr） | 结构化文本 | 容器启动后持续输出 | 由 TOS DockerEngine 日志驱动管理，可通过容器管理器或 `docker logs lfy-remark42` 查看 | 随容器生命周期管理 |

## 配置与健康检查

- **环境变量**（零硬编码密钥）：
  - `TZ=${TZ:-Asia/Shanghai}`：时区设置（支持覆盖；Alpine 基础镜像内置 `tzdata`，无需 root 修改 `/etc/localtime`）
  - `REMARK_URL=${REMARK_URL:-http://127.0.0.1:18442}`：对外访问根 URL（公网部署请改为真实 HTTPS 域名）
  - `SITE=${SITE:-remark}`：站点标识符（`site_id`）
  - `AUTH_ANON=${AUTH_ANON:-true}`：默认开启匿名评论便于离线体验（公网生产环境可按需设为 `false`）
- **健康检查**：每 `30s` 执行容器内置 `/usr/local/bin/healthcheck`（`timeout: 5s`、`retries: 3`、`start_period: 15s`），以 `1001:1001` 身份调用 `curl --noproxy '*' -s -o /dev/null -fS http://localhost:8080/ping` 验证服务返回 `200 OK pong`。
- **应用元数据**：通过 `x-app-meta.web` 声明 Web 端口入口（`port: 18442`，`protocol: http`）。

## 本地构建

在 `lfy-remark42/` 目录下执行构建脚本（支持 Linux、macOS 与 Windows Git Bash）：

```bash
cd lfy-remark42
./build.sh
```

脚本将从 `src/` 读取源文件，自动去除 BOM 并将换行符规范化为纯 LF，分别生成 `platform` 为 `x86_64` 与 `aarch64` 的 `config.ini`，打包输出以下两个双架构安装归档（根目录仅包含 `config.ini`、`lfy-remark42.lang`、`lfy-remark42.svg`、`docker-compose.yml` 共 4 个 `0644` 常规文件，并自动完成完整性自检）：

- `dist/lfy-remark42-x86_64.tar.gz`
- `dist/lfy-remark42-aarch64.tar.gz`

## 售后与技术支持

- 打包维护者：`LFY`
- 售后联系邮箱：`2160763843a@gmail.com`
- 打包仓库 Issue：<https://github.com/2160763843a-cpu/lfy-remark42-tos7/issues>
- 上游官方文档：<https://remark42.com/docs/getting-started/installation/>
- 上游项目仓库：<https://github.com/umputun/remark42>

> 问题反馈提示：与 TerraMaster TOS 7 打包适配相关的问题请提交至上方打包仓库 Issue 或联系维护者邮箱；与 Remark42 功能本身相关的问题请反馈至上游仓库或社区。

## 更新日志

### 1.19.0
- 首次发布，适配 TerraMaster TOS 7.0+（`x86_64` / `aarch64` 双架构）
- 原样引用 Docker Hub 官方多架构镜像 `umputun/remark42:v1.19.0`
- 配置非 root 运行用户（`1001:1001`）、100% 离线启动默认值、首次启动自动原子生成 256-bit 随机 `SECRET`（`data/.secret`，`0600`）、端口映射 `18442:8080`、持久化目录 `./data:/srv/var`、`/usr/local/bin/healthcheck`（`/ping`）健康检查、`x-app-meta` 元数据与完整 26 语言 `lfy-remark42.lang`

## 许可证与合规声明

- **打包文件许可证**：本仓库中的 TOS 7 打包配置、构建脚本、原创图标与说明文档（`src/`、`build.sh`、`README.md`）采用 **MIT License** 发布，详见 [LICENSE](./LICENSE)。
- **上游软件许可证**：上游项目 **Remark42**（<https://github.com/umputun/remark42>，`Copyright (c) 2021 Umputun`）采用 **MIT License** 开源，完整未删节的上游 MIT 许可证全文附于 [LICENSE](./LICENSE)。
- **未修改原样分发声明**：本应用仅通过 `docker-compose.yml` 引用 Docker Hub 官方发布的 `umputun/remark42:v1.19.0` 镜像，未修改或重新编译任何上游 Remark42 源码或二进制文件。

## Privacy Policy

Privacy policy (data stored on your NAS, retention, user rights, security
measures, third-party sharing, deletion channel):
https://github.com/2160763843a-cpu/lfy-remark42-tos7/blob/main/PRIVACY.md

Third-party API disclosure: No third-party APIs are called by default. Optional OAuth login providers, if you configure them, exchange authentication data with the provider you choose.

## 审核整改说明（清单 TOS-APP-CL-20261231-01）

- On Hold 原因（应用打不开）：上游 Remark42 根路径 `/` 按设计返回 404，内置界面在 `/web/`。原包 config.ini 的打开地址指向根路径，已改为 `http://${ip}:18442/web/`；本地实测 `/web/` 返回 200、`/api/v1/ping` 返回 pong。
- C10/C2：源码仓库公开，README 完整；上游 MIT 许可证全文见 LICENSE，应用名为 Remark42 (Community)，图标自绘，与上游无隶属关系。
- C3：隐私政策见 PRIVACY.md（https://github.com/2160763843a-cpu/lfy-remark42-tos7/blob/main/PRIVACY.md），覆盖保存期、用户权利、安全措施、第三方共享与删除渠道。
- T1（CVE）：原样引用官方镜像 umputun/remark42:v1.19.0 不做修改，上游发布修复版本后第一时间升级；局域网非 root（1001:1001）运行，未修复前请勿直接暴露公网。
