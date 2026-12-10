# NAS Docker 部署

本项目使用两个容器：`web` 提供网页和 API，`scheduler` 是唯一的定时推送进程。请不要额外启动第二个 `scheduler` 容器，否则同一时点可能重复推送。

## 群晖 Container Manager 项目（使用已发布镜像）

一个项目可以统一管理 Web 和 scheduler，包括启动、停止、日志和更新；项目内仍有两个容器。群晖的项目功能使用 Compose 编排，参见 [群晖项目说明](https://kb.synology.cn/zh-cn/DSM/help/ContainerManager/docker_project)。

### 准备项目文件

1. 在 File Station 创建项目目录，例如 `/volume1/docker/gold-data`。
2. 将本仓库的 [compose.synology.yaml](compose.synology.yaml) 上传到该目录，命名为 `docker-compose.yml`。它是一份完整配置，不需要同时上传源码、Dockerfile 或原来的 `compose.yaml`。
3. 将 [.env.example](.env.example) 复制为 `.env`，放在同一目录。注意文件名不能是 `.env.txt`；Compose 从项目目录读取此文件，详见 [Docker 环境变量说明](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/)。
4. 在 `.env` 中添加 `GOLD_IMAGE=实际镜像仓库/gold-data:标签`，值取自现有容器的完整镜像名称，例如使用已经验证的 `sha-...` 标签，或更新用的 `latest`。Web 和 scheduler 共用该值，不能把容器名称当作镜像名称。保留原来的 `GOLD_ADMIN_TOKEN`、`GOLD_HOST_PORT` 和其他使用中的配置；全新部署时需替换示例管理令牌。如果原来的 NAS 本地端口是 `8085`，就填 `GOLD_HOST_PORT=8085`，容器内部仍是 `5080`。

`.env` 只需在首次部署时准备。行情方式和推送渠道仍在后台页面切换、保存，不需要反复编辑此文件。

### 将现有两个容器迁入项目

先核对旧容器挂载到 `/app/data` 的位置，并备份其中的 `push_channels.json`、`market_data.json`（若存在）。只有重新挂载原数据，后台已保存的设置才会继续保留。可在容器详情查看挂载；也可用以下只读命令确认，不会输出令牌和 Webhook：

```bash
docker inspect gold-data-web gold-data-scheduler --format '{{.Name}} image={{.Config.Image}} mounts={{json .Mounts}} ports={{json .HostConfig.PortBindings}}'
```

- **原来使用命名数据卷**：将 `docker-compose.yml` 最后的 `volumes` 段替换如下，`name` 填检查得到的真实卷名。不要直接猜卷名；`external: true` 会要求该卷已存在，避免拼写错误时意外创建空卷。参考 [Docker 外部卷说明](https://docs.docker.com/reference/compose-file/volumes/#external)。

  ```yaml
  volumes:
    push-runtime:
      external: true
      name: 实际旧数据卷名
  ```

- **原来绑定 NAS 文件夹**：将两个服务中的 `- push-runtime:/app/data` 都改成 `- "/实际原目录:/app/data"`，并删除文件末尾的顶层 `volumes` 段。使用原目录和原写入权限，两个容器必须指向同一处。
- **原来未挂载数据，或两个容器的目录不同**：先从旧 Web 容器备份实际使用的配置，统一迁移到同一共享目录后再启动项目；也可明确选择新数据卷，再从后台重新录入渠道和行情设置。不要在备份前删除旧容器。若曾自定义配置文件路径，需同时迁移对应文件并校对路径。

准备好文件后，停止旧 `gold-data-scheduler` 和 `gold-data-web`，将它们改名为带 `-old` 后缀的名称，为项目释放容器名与端口。新项目会创建由它管理的新容器，不会直接接管手工创建的容器；仅停止旧容器不能解决同名冲突。保留旧容器和数据作回退，验证新项目正常后再移除旧容器，保留数据卷。旧调度器在此期间应一直停止。

### 创建、验证和更新

在 **Container Manager → 项目 → 新增** 中填写：

| 项目项 | 设置 |
| --- | --- |
| 项目名称 | `gold-data` |
| 路径 | 上述项目目录，如 `/volume1/docker/gold-data` |
| 配置来源 | 使用该目录中的 `docker-compose.yml`；也可选择上传配置文件 |
| 完成后启动 | 启用 |

此配置没有 `build`，项目部署使用镜像，不在 NAS 上安装 Python 依赖。Web 健康检查通过后 scheduler 才启动；只有 Web 暴露端口。首次全新部署会创建共享数据卷，已有部署则使用上一步保留的存储。

启动后访问 `http://NAS_IP:配置的本地端口/api/info`，并在后台读取行情设置和推送渠道确认保存数据仍在。检查两个容器都在运行，旧 scheduler 保持停止；如果已有域名反代，保留原端口即可继续使用。

以后更新时，先在「映像」中下载 `GOLD_IMAGE` 指定的新镜像，再对项目执行重新构建/重新创建，使两个容器一起使用新镜像；单独停止再启动通常仍使用原容器镜像。也可在该项目目录通过 SSH 执行：

```bash
docker compose -p gold-data -f docker-compose.yml pull
docker compose -p gold-data -f docker-compose.yml up -d
docker compose -p gold-data -f docker-compose.yml ps
```

以上命令假定项目名为 `gold-data`；自定义名称时应保持 `-p` 一致。更新保留数据卷，行情方式切换则直接在后台保存即可，无需执行这些更新命令。

下面第 1～4 节是源码构建部署方式，适用于将整个仓库放在 NAS 上的场景。

## 1. 准备配置

在项目目录执行：

```bash
cp .env.example .env
```

编辑 `.env`，将 `GOLD_ADMIN_TOKEN` 改为高强度随机值。启动服务后，打开后台「推送管理」，输入管理令牌并在「推送渠道配置」中填写机器人 Webhook、飞书签名密钥（如有）和实际可访问的 `link_url`。

机器人密钥由 Compose 的 `push-runtime` 数据卷持久化，页面不会回显，也不会进入镜像或版本库。

## 2. 构建并启动

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f web
```

默认通过 `http://NAS_IP:5080` 访问；健康检查地址为 `http://NAS_IP:5080/api/info`。群晖 Container Manager 可在“项目”中选择本目录的 `compose.yaml` 创建项目，或通过 SSH 运行以上命令。

## 3. 反向代理与 HTTPS（推荐）

若由群晖反向代理、Nginx Proxy Manager 或其他网关提供域名和 HTTPS，将 `.env` 中的端口设为：

```env
GOLD_HOST_PORT=127.0.0.1:5080
```

然后把反向代理的上游设为 `http://127.0.0.1:5080`，并在后台将已启用渠道的管理界面链接改为 HTTPS 域名。若反向代理运行在另一个 Docker 容器中，不要使用 `127.0.0.1`；应把两个服务加入同一 Docker 网络，并以服务名访问。

若前端必须从不同域名直接访问 API，在 NAS 的 `.env` 中配置前端页面的实际来源（不是 API 地址）：

```env
GOLD_CORS_ALLOWED_ORIGINS=https://frontend.example.com
```

多个前端来源用英文逗号分隔。服务只会向明确列出的 `http` 或 `https` 来源返回 CORS 响应头；请勿设置通配符 `*`。修改后执行 `docker compose up -d --build` 使配置生效。

## 4. 更新与排查

```bash
# 更新代码后重新构建并重建容器（Web 会有短暂中断）
docker compose up -d --build

# 查看两个容器的日志
docker compose logs -f web scheduler

# 停止并删除容器（保留推送配置数据卷）
docker compose down
```

管理接口继续使用请求头 `X-Admin-Token`，其值为 `.env` 中的 `GOLD_ADMIN_TOKEN`。Compose 的 `scheduler` 只有一个副本；不要通过横向扩容该服务。

## 5. 容器停止或反复重启时

**先采集退出信息，再重建容器**。重建会丢失旧容器的退出状态和重启计数。在 NAS 的 SSH 终端、项目目录内执行：

```bash
sh scripts/diagnose-nas.sh

# 若在 NAS 界面中自定义了容器名，把实际名称作为参数传入
sh scripts/diagnose-nas.sh your-web-container your-scheduler-container

# 本地查看异常发生前后的应用日志；分享前遮盖令牌、Webhook 等敏感值
docker compose logs --timestamps --tail=200 web scheduler
```

脚本只读取退出码、OOM 标记、重启策略、内存限制、资源占用、Docker 事件和磁盘空间；不输出环境变量或应用日志。Docker 只保留有限的近期事件，NAS/Docker 重启或容器重建后可能无法查到旧故障。`docker stats` 是采集时的快照，不代表故障时的内存峰值。

| 证据 | 判断与处理 |
| --- | --- |
| `OOMKilled=true` 或 `oom` 事件 | 存在内存不足杀进程记录。结合 NAS 总内存、其他容器占用和本容器限制排查；调整过小的容器内存上限或腾出主机内存。不要直接设置更小的 `mem_limit`。 |
| `ExitCode=137`，但没有 OOM 证据 | 进程收到了 `SIGKILL`；还可能是停止超时或外部强制终止，不能只凭 137 判定内存不足。结合 `kill` 事件与 NAS 系统日志检查。 |
| `ExitCode=1` 或 `State.Error` 有内容 | 对照应用末尾日志检查依赖导入失败、配置错误、卷权限和端口冲突等启动问题。 |
| `ExitCode=143`、`stop`/`kill` 事件 | 通常是 `SIGTERM` 停止，检查 NAS 定时任务、自动更新、休眠/关机和人工操作。 |
| `RestartPolicy=no` | NAS 界面手工建容器没有继承 Compose 配置。启用异常退出后自动重启，或用本项目 Compose 重建。 |
| 容器运行但 `unhealthy` | 属于健康检查失败，需要进一步排查请求阻塞；普通 Docker Compose 不会仅因 `unhealthy` 自动重启容器。 |

仓库的 `unless-stopped` 策略用于退出后的自动恢复；手动停止的容器不会自行恢复。退出码与事件需一起判断，详见 [Docker 重启策略](https://docs.docker.com/engine/containers/start-containers-automatically/)。

## 6. 已配置的稳定性措施与边界

- 镜像默认通过 Waitress 监听 `0.0.0.0:5080`，Compose 使用同一个默认命令。在 NAS 界面直接使用镜像时，请清除旧的 `python gold_service.py` 自定义启动命令；镜像里的 `CMD` 不会覆盖界面中保存的命令。
- Web 使用 4 个工作线程、最多 64 个活动连接、64 个待接入连接，空闲连接超时 60 秒；请求体和输出缓冲高水位均为 1 MiB。输出缓冲高水位用于背压，不限制历史行情响应的总大小。这些设置约束部分资源开销，不是整个进程的内存上限。
- Compose 为两个服务启用 `init`、30 秒停止宽限期，并将每个容器日志轮转为最多 3 份、每份 10 MiB，避免日志长期无限增长。轮转不会立即清理旧容器日志，需重建容器生效，参见 [Docker 日志配置](https://docs.docker.com/engine/logging/drivers/json-file/)。
- 镜像启用 Python `faulthandler`，部分原生崩溃会把 Python 栈写入容器日志；OOM 或 `SIGKILL` 不能靠 Python 捕获。
- `init` 与停止宽限期不等于业务任务已实现优雅退出；更新时尽量避开推送窗口。

**行情请求与缓存保护**：`sge_client.py` 同时支持直连上金所和通过 AkShare 获取实时分时、历史日线。两种方式的连接超时均为 3.05 秒，读取空闲超时为 10 秒；超时和解析失败会走现有失败响应，不自动重试、不把失败当成有效行情缓存。直连方式会在解析前检查 HTTP 错误；AkShare 方式使用 SDK 自身的请求及解析逻辑，并通过其原生 `set_timeout` 配置超时，不修改全局 Requests。连接/读取超时不是整个请求的硬截止时间（DNS 解析、多 IP 连接尝试、持续慢速传输等可能使总时长更长），参见 [Requests 超时说明](https://requests.readthedocs.io/en/latest/user/advanced/#timeouts)。Waitress 的 `channel_timeout` 只针对客户端空闲连接，不能代替上游请求超时。

缓存的全局锁只保护内存状态；网络请求和指标计算都在锁外执行。同一行情类型、品种的并发缓存刷新共享一次抓取及其结果/异常，不同缓存键互不等待。等待同一刷新最多 20 秒，等待超时不会取消原请求或额外发起重复抓取；这是等待请求的限制，不是后台任务的强制终止机制。有效缓存仍可直接读取，强制刷新跳过已有缓存，但会合并正在进行的同键刷新。失败不会覆盖仍有效的旧缓存，也不会把过期数据当作新数据返回。

历史行情刷新与指标计算并发时，通过历史数据快照身份校验，避免旧计算结果重新写入已失效的指标缓存。刷新之前已经开始的请求可完成并返回它使用的旧快照，新快照的计算不必等待它。测试覆盖实际本地 HTTP 读取超时、失败恢复、同键合并、不同键并发、缓存过期和指标失效竞态：

```bash
source .venv/bin/activate
python -m unittest discover -s tests -v
```

测试不会访问真实行情源或发送推送；其中一个测试临时监听 `127.0.0.1` 的随机端口以模拟无响应源站。这些应用层修复能降低阻塞风险，但仍需 NAS 的退出记录才能确认容器停止的根因。

AkShare 已固定为 `1.20.65`，避免重新构建时因接口改名漂移。其他依赖仍使用版本下限，每次重新构建可能安装不同版本。生产环境宜保留已验证的镜像版本以便回滚；避免通过定时重启或盲目增大线程数掩盖故障。

## 7. 切换行情获取方式

首次更新到支持后台切换的镜像后，打开后台首页的「行情设置」：

1. 输入现有的 `GOLD_ADMIN_TOKEN`，页面自动读取当前设置。
2. 选择「直连上金所」或「AkShare」。
3. 点击「保存并切换」，看到成功提示即可。以后切换无需再修改环境变量、重启或重建容器。

| 值 | 获取方式 |
| --- | --- |
| `direct`（默认） | Requests 直接访问上金所；启动时不导入 AkShare。 |
| `akshare` | 使用固定版本 AkShare 的 `spot_realtime_sge` 与 `spot_hist_sge`，由 SDK 获取并解析同一上金所数据源。 |

第一次安装本功能时，Web 和 scheduler 都需更新到同一新版本。使用本仓库源码构建：

```bash
docker compose up -d --build --force-recreate web scheduler
curl http://127.0.0.1:5080/api/info
```

若在 NAS 界面直接创建容器，第一次先拉取新镜像并重建 Web 和 scheduler，确保两者挂载同一个 `/app/data` 数据卷。后续切换全部通过页面操作。Compose 已共享此目录；不要只更新 Web 而保留旧版 scheduler。

配置以原子替换方式保存为 `/app/data/market_data.json`，默认与 `GOLD_PUSH_CONFIG_PATH` 指定文件同目录；可用 `GOLD_MARKET_CONFIG_PATH` 指定路径，但 Web 与 scheduler 必须指向同一个共享文件。已保存的设置优先于环境变量 `GOLD_SGE_PROVIDER`，容器重启后仍保留。未保存设置时才使用环境变量的初始值（默认 `direct`）。

Web 的下一次请求和 scheduler 的下一次推送会自动读取新配置，并使用全新缓存；正在处理的请求/推送保留原方式直到完成，其结果不会写回新的缓存实例。同一请求中的历史数据、指标和方式标识始终使用同一实例。配置读取异常时保留最近有效设置并记录日志；保存失败或 SDK 不可用时页面会报错，原有配置继续有效。

`/api/info` 的 `data_provider` 显示当前生效方式；管理接口 `GET /api/market/config` 可查看设置，`PUT /api/market/config` 接收 `{"provider":"akshare"}` 或 `{"provider":"direct"}`，两者均要求 `X-Admin-Token`。页面保存后会清除已展示的旧行情，并忽略切换前尚未完成的页面刷新结果，重新刷新价格即可查看新方式的数据。

AkShare 模式要求安装 `requirements.txt` 指定的依赖（Python 至少 3.11.5，镜像使用 3.12）。不兼容的旧 SDK 会阻止保存该选项，不退回到无超时请求。若旧版日志显示 `spot_quotations_sge` 属性不存在，是旧调用名称与新版 AkShare 不兼容；本版本已使用新版实时接口名称。
