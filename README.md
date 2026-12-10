# 🏅 黄金与白银价格服务

**上金所黄金、白银行情 API 与钉钉、飞书交易时段快报服务**

集成数据获取、推送通知和Web管理的完整解决方案。

🌐 **服务地址**: http://127.0.0.1:5080

## 🚀 快速开始

### NAS Docker 部署

项目已提供 Docker Compose 编排：Web/API 与定时推送调度器会以两个容器运行，确保定时推送只有一个实例。

```bash
cp .env.example .env
# 编辑 .env，设置高强度 GOLD_ADMIN_TOKEN
docker compose up -d --build
```

完整的 NAS、反向代理和更新说明见 [NAS_DEPLOYMENT.md](NAS_DEPLOYMENT.md)。

群晖 Container Manager「项目」可用 [compose.synology.yaml](compose.synology.yaml)
直接运行已发布镜像，统一管理这两个容器，无需在 NAS 上构建源码。将它保存为
`docker-compose.yml`，与填写好的 `.env` 放在同一目录；迁移现有容器时先按部署文档
沿用原数据卷和端口，再停用旧容器。

行情支持 `direct`（默认直连上金所）和 `akshare` 两种获取方式。在后台「行情设置」
输入管理令牌、选择方式并点击「保存并切换」，后续查询与定时推送自动生效，无需修改
环境变量或重启容器。`/api/info` 的 `data_provider` 显示生效配置。两种方式保留相同的
连接/读取超时、缓存和接口字段；`GOLD_SGE_PROVIDER` 仅作为尚未保存配置时的初始值。

### 安装依赖
使用 Python 3.11.5 或以上版本；Docker 镜像使用 Python 3.12。
```bash
# 在项目目录创建独立虚拟环境，避免修改系统或 Homebrew 管理的 Python
python3 -m venv .venv
source .venv/bin/activate

# 安装项目依赖
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

每次运行服务前，先执行 `source .venv/bin/activate`。请勿使用 `--break-system-packages` 绕过系统 Python 的保护。

### 启动服务
```bash
# Web/API 服务（默认仅监听本机）
# 请先执行 source .venv/bin/activate
python gold_service.py

# 定时推送必须作为单独的单实例进程运行
python gold_service.py --scheduler-only
```

### 配置推送渠道
1. 设置管理令牌（请使用随机且足够长的值）：`export GOLD_ADMIN_TOKEN='请替换为随机令牌'`。
2. 打开后台的「推送管理」，输入管理令牌后点击「读取渠道配置」。
3. 填入钉钉或飞书 Webhook，勾选对应渠道并保存；飞书若启用签名校验，再填入签名密钥。
4. 保存后立即生效；调度器会在下一次推送前读取最新配置，无需重启。

## 🌟 核心功能

### 1️⃣ 贵金属价格API
- 🏅 **黄金**: 上金所 `Au99.99` 实时分时与交易日日线（元/克）
- 🥈 **白银**: 上金所 `Ag99.99` 实时分时与交易日日线（元/千克）
- 🌙 **夜盘语义**: 夜盘 20:00 至次日 02:30；夜盘与其后的日盘同属一个交易日。周五夜盘归入下周一。节假日以源站实际行情为准。
- 🧊 **源站保护**: 实时分时缓存 60 秒；历史日线及技术指标在工作日日间刷新窗口缓存 30 分钟，其余时段缓存 12 小时。
- ⏱️ **请求保护**: 上金所连接超时 3.05 秒、读取空闲超时 10 秒；同一行情并发刷新合并，其他品种和行情类型互不阻塞，等待同一刷新最多 20 秒。
- ⚠️ **实时异常处置**: 因上游数据源偶发在分钟行情末尾返回异常占位报价，接口会将末尾 1 分钟报价与前一有效报价比较；偏差达到或超过 1.36% 时丢弃该条，避免错误值进入接口响应和缓存。
- 🔌 **标准接口**: RESTful API 设计，JSON 格式响应

### 2️⃣ 推送服务
- ⏰ **定时推送**: 工作日 09:02 日盘开盘、13:32 午盘开盘、15:32 日线收盘
- 📱 **手动推送**: 日盘开盘、模拟日线收盘、KDJ 策略快报
- 🧪 **测试功能**: 一键测试已启用的钉钉、飞书推送连接
- 🗓️ **数据保护**: 仅在对应开盘后五分钟取得首个有效报价时发送；15:32 官方日线尚未发布时，按当日实时分时行情聚合并明确标注。

### 3️⃣ Web管理界面
- 📋 **多标签设计**: 价格数据/钉钉推送/API文档
- 🔄 **实时刷新**: 价格数据实时查看和刷新
- 🔐 **受保护操作**: 手动推送需提供管理令牌
- 🧭 **独立调度**: 定时任务由单独的单实例进程运行

## 📋 API接口文档

### 黄金与白银价格API
```bash
# 获取实时价格
curl http://localhost:5080/api/gold/spot_quotations_sge

# 获取历史价格 (最近5天)
curl http://localhost:5080/api/gold/spot_hist_sge?days=5

# 获取当前交易时段、时区、交易日归属和夜盘说明
curl http://localhost:5080/api/market/session

# 获取黄金日线 SMA（默认最近 60 个已计算交易日，MA5/10/20/30/60）
curl 'http://localhost:5080/api/gold/indicators/sma?days=60&windows=5,10,20,30,60'

# 获取黄金日线 KDJ（默认最近 60 个交易日）
curl 'http://localhost:5080/api/gold/indicators/kdj?days=60'

# 获取黄金日线 MACD（默认最近 60 个交易日）
curl 'http://localhost:5080/api/gold/indicators/macd?days=60'

# 获取API信息
curl http://localhost:5080/api/gold/info

# 获取实时白银价格
curl http://localhost:5080/api/silver/spot_quotations_sge

# 获取白银历史价格 (最近5天)
curl http://localhost:5080/api/silver/spot_hist_sge?days=5
```

实时接口会返回 `symbol`、`unit`、`data_source` 和 `market` 元数据。`market.trading_day`
是上金所交易日标签，不能用自然日替代；实时分时的 `时间` 为带 `+08:00` 的 ISO-8601 时间。

历史接口的 `days` 是正整数；省略时返回全部可用日线，`days<=0` 或非整数返回 HTTP 400。
历史 OHLC 是完整交易日数据，包含此前夜盘和其后的日盘；它不是银行积存金、纸黄金或国际现货的直接报价。

### 黄金日线技术指标 API

`GET /api/gold/indicators/sma` 基于上海黄金交易所 `Au99.99` 历史日线的
`close`（元/克）计算简单移动平均线。窗口只按实际交易日滚动，不补周末或节假日；
计算会先在完整的已缓存历史序列上完成，再取最近记录，因此返回的首条记录也能拥有
足够历史时的 MA60。

| 参数 | 说明 |
|---|---|
| `days` | 返回最近多少个已计算交易日；默认 `60`，范围 `1`–`365`。 |
| `windows` | 逗号分隔的 SMA 窗口；默认 `5,10,20,30,60`，仅支持这五个值。 |

非法参数（包括 `days <= 0`、`days > 365`、非整数或不支持的窗口）返回 HTTP `400`，不会静默忽略。
历史交易日不足窗口时，对应 `maN` 为 `null`；`available_history_count` 给出清洗后的可用历史日线数量。

示例：

```json
{
  "status": "success",
  "timestamp": "2026-07-27T10:30:00.000+08:00",
  "symbol": "Au99.99",
  "unit": "元/克",
  "basis": "close",
  "windows": [5, 10, 20, 30, 60],
  "data": [
    {
      "date": "2026-07-24",
      "close": 812.34,
      "ma5": 809.12,
      "ma10": 805.68,
      "ma20": 798.31,
      "ma30": 792.45,
      "ma60": 783.67
    }
  ],
  "latest": {
    "date": "2026-07-24",
    "close": 812.34,
    "ma5": 809.12,
    "ma10": 805.68,
    "ma20": 798.31,
    "ma30": 792.45,
    "ma60": 783.67
  },
  "count": 60,
  "available_history_count": 120
}
```

后续白银可沿用完全相同的响应模型扩展为 `/api/silver/indicators/sma`；EMA、布林带等也应继续归入 `indicators` 路径。

### 黄金日线 MACD API

`GET /api/gold/indicators/macd` 基于 `Au99.99` 完整历史日线的 `close`（元/克）
计算 MACD，并仅返回 `DIF` 与 `DEA`。计算使用常见的 `12,26,9` 参数：
`DIF=EMA(12)-EMA(26)`，`DEA=EMA(9, DIF)`；EMA 以首个有效收盘价初始化。
`days` 规则与 SMA 相同：默认 `60`，范围 `1`–`365`；始终先计算完整缓存历史，
再截取最近记录。

```json
{
  "status": "success",
  "symbol": "Au99.99",
  "unit": "元/克",
  "basis": "close",
  "parameters": {
    "fast_period": 12,
    "slow_period": 26,
    "signal_period": 9
  },
  "data": [
    {
      "date": "2026-07-24",
      "close": 812.34,
      "dif": 4.21,
      "dea": 3.86
    }
  ],
  "latest": {
    "date": "2026-07-24",
    "close": 812.34,
    "dif": 4.21,
    "dea": 3.86
  },
  "count": 60,
  "available_history_count": 120
}
```

### 黄金日线 KDJ API

`GET /api/gold/indicators/kdj` 基于 `Au99.99` 历史日线 `high`、`low`、`close`
计算 KDJ。`days` 的规则与 SMA 相同：默认 `60`，范围 `1`–`365`；计算始终先使用完整缓存历史，再截取最近记录。

计算口径为常见的 `9,3,3`：9 个交易日滚动 RSV，K 和 D 以 `50` 为初值，按
`K=(2×前K+RSV)/3`、`D=(2×前D+K)/3` 递推，`J=3K-2D`。不足 9 个交易日时 `k`、`d`、`j` 为 `null`；高低价区间为零时 RSV 按中性值 `50` 处理。

```json
{
  "status": "success",
  "symbol": "Au99.99",
  "unit": "元/克",
  "basis": "high-low-close",
  "parameters": {
    "rsv_window": 9,
    "k_smoothing_period": 3,
    "d_smoothing_period": 3,
    "initial_k": 50,
    "initial_d": 50
  },
  "data": [
    {
      "date": "2026-07-24",
      "close": 812.34,
      "k": 68.12,
      "d": 63.45,
      "j": 77.46
    }
  ],
  "latest": {
    "date": "2026-07-24",
    "close": 812.34,
    "k": 68.12,
    "d": 63.45,
    "j": 77.46
  },
  "count": 60,
  "available_history_count": 120
}
```

### 推送服务API
```bash
# 先在服务端设置 GOLD_ADMIN_TOKEN；所有管理接口均需此请求头
export GOLD_ADMIN_TOKEN='请替换为随机令牌'

# 测试所有已启用的推送渠道
curl -X POST -H "X-Admin-Token: $GOLD_ADMIN_TOKEN" http://localhost:5080/api/push/test

# 仅测试飞书推送（飞书未配置或禁用时返回 409）
curl -X POST -H "X-Admin-Token: $GOLD_ADMIN_TOKEN" http://localhost:5080/api/push/test/feishu

# 手动推送开盘价
curl -X POST -H "X-Admin-Token: $GOLD_ADMIN_TOKEN" http://localhost:5080/api/push/opening

# 手动推送收盘价
curl -X POST -H "X-Admin-Token: $GOLD_ADMIN_TOKEN" http://localhost:5080/api/push/closing

# 查看独立调度器的规则说明（不能从 Web Worker 启停）
curl -H "X-Admin-Token: $GOLD_ADMIN_TOKEN" http://localhost:5080/api/service/status
```

`/api/service/start` 与 `/api/service/stop` 已停用，避免 Gunicorn 多 Worker 重复启动调度器。请使用进程管理器启动或停止 `python gold_service.py --scheduler-only`。

## ⚙️ 推送渠道配置

### 创建钉钉机器人
1. 在钉钉群中点击 **群设置** → **智能群助手** → **添加机器人**
2. 选择 **自定义** 机器人
3. 设置机器人名称（如：黄金价格播报）
4. 选择安全设置（建议选择 **自定义关键词**，添加关键词如："黄金"、"价格"）
5. 复制生成的 **Webhook地址**

创建后，在后台「推送管理 → 推送渠道配置」中粘贴 Webhook，勾选“启用钉钉推送”并保存。

### 创建飞书机器人
1. 在目标飞书群中进入 **群设置** → **群机器人** → **添加机器人**。
2. 选择 **自定义机器人**，复制生成的 Webhook 地址。
3. 在后台「推送管理 → 推送渠道配置」中粘贴 Webhook，勾选“启用飞书推送”并保存。

如果飞书机器人启用了“签名校验”，将对应密钥填入后台的“飞书签名密钥”；未启用时留空。飞书使用消息卡片推送，因此现有行情快报的 Markdown 格式和链接会保留。Webhook 与密钥仅保存在服务端数据卷中，管理页面不会回显。

## 🎯 使用场景

| 场景 | 功能 | 使用方式 |
|------|------|----------|
| 📱 **个人投资** | 实时监控金价变动 | Web界面查看 + 定时推送 |
| 🔌 **程序集成** | 获取金价数据 | 调用API接口 |
| 👥 **团队协作** | 统一价格信息 | 共享Web界面 + 群推送 |

## 📊 推送消息格式

### 📈 日盘开盘快报（工作日 09:02）
```
📈 黄金日盘开盘播报

📅 所属交易日: 2026-07-29
⏱ 首个有效报价: 09:00:00（Asia/Shanghai）
🏅 品种: Au99.99（上海黄金交易所）
💰 开盘价: 825.50 元/克
```

### 💼 日线收盘快报（工作日 15:32）
```
💼 黄金日线收盘播报

📅 交易日: 2026-07-29
⏱ 推送时间: 15:32:00（Asia/Shanghai）
🏅 品种: Au99.99（上海黄金交易所）

💰 开盘价: 825.50 元/克
💰 收盘价: 828.20 元/克
📊 最高价: 830.00 元/克
📊 最低价: 824.00 元/克

📈 前一日收盘: 826.00 元/克
📈 涨跌额: +2.20 元/克
📈 涨跌幅: +0.27%

日线高低开收包含此前夜盘与当日日盘；并非银行积存金报价。
```

## 🛠️ 技术架构

| 层次 | 技术栈 | 说明 |
|------|--------|------|
| **后端** | Flask + Requests / AkShare + pandas + schedule | Web框架 + 可切换的上金所行情获取与计算 + 定时任务 |
| **前端** | 原生JS + CSS3 | 响应式Web界面 |
| **推送** | 钉钉、飞书机器人 API | 消息推送服务 |
| **部署** | 单文件运行 | 无复杂依赖 |

## 📁 项目结构

```
📦 gold-Date/
├── 🏅 gold_service.py          # 主服务程序（唯一运行文件）
├── 📁 data/push_channels.json  # 后台自动生成的渠道配置（不回显密钥）
├── 📋 requirements.txt         # 依赖包列表
└── 📖 README.md               # 项目文档
```

**核心特点**: 单文件部署，配置简单，功能完整！

## ⚠️ 注意事项

| 项目 | 说明 |
|------|------|
| 🌐 **网络要求** | 确保能访问已启用的钉钉或飞书 API 与上金所行情源 |
| ⚙️ **配置检查** | 首次使用请在后台填写机器人 Webhook 地址 |
| 🔐 **管理令牌** | 必须设置 `GOLD_ADMIN_TOKEN` 才能手动或测试推送 |
| ⏰ **时区设置** | 推送时间固定使用 Asia/Shanghai（09:02 / 13:32 / 15:32） |
| 📅 **工作日历** | 周末不调度；法定节假日由源站实际行情和完整日线二次确认 |
| 🔌 **端口设置** | 默认端口5080，如冲突可修改 |

## 🔧 故障排除

### 常见问题
- **推送失败**: 检查webhook地址、机器人安全设置
- **数据异常**: 查看容器日志中的上金所超时、HTTP 或解析错误；排查步骤见 [NAS_DEPLOYMENT.md](NAS_DEPLOYMENT.md)。
- **端口冲突**: 修改 `gold_service.py` 中的端口号
- **依赖缺失**: 运行 `pip install -r requirements.txt`

## 🚀 部署方式

### 开发环境
```bash
export GOLD_ADMIN_TOKEN='请替换为随机令牌'
python gold_service.py                         # Web/API
python gold_service.py --scheduler-only        # 定时推送（另一个终端）
```

### 生产环境
```bash
# Web/API：可使用多个 Gunicorn Worker
pip install gunicorn
GOLD_ADMIN_TOKEN='请替换为随机令牌' gunicorn -w 4 -b 127.0.0.1:5080 gold_service:app

# 定时推送：必须只启动一个实例；建议由 systemd、supervisor 或容器编排守护
python gold_service.py --scheduler-only
```

如需对外提供 Web/API，请在反向代理后通过 HTTPS 暴露，并限制管理页面和管理接口的访问来源。

## 🎉 项目总结

这是一个**完整的、生产就绪的**黄金价格服务解决方案：

- 🎯 **功能完整**: 数据获取 + 推送通知 + Web管理
- 🚀 **部署简单**: 单文件运行，配置简单
- 💪 **部署安全**: 管理接口令牌保护，调度进程单实例运行
- 🎨 **界面友好**: 现代化Web界面，操作直观
- 🔧 **易于扩展**: 模块化设计，便于二次开发

**适合所有需要金价监控的个人和团队使用！**

---

**🏅 数据来源**: 上海黄金交易所 Au99.99 / Ag99.99（直连或经 AkShare 获取）
**🔧 技术栈**: Flask + Requests / AkShare + pandas + 钉钉API
**📅 版本**: 2.3.0 (2026-07-29)
