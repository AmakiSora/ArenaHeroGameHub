# ArenaGame

<p><strong>Arena Hero</strong> 自动战术机器人 + 实时 Web 仪表盘。</p>
<p>
  <img alt="Python" src="https://img.shields.io/badge/python-3.12-blue">
  <img alt="arena-hero" src="https://img.shields.io/badge/arena--hero-%E2%89%A50.2.9-green">
  <img alt="dashboard port" src="https://img.shields.io/badge/dashboard%20port-4399-orange">
</p>

一个事件驱动的自动战术脚本，通过 <code>arena-hero</code> SDK 以 WebSocket 长连接加入 Arena Hero 对局，每个 Tick 接收完整状态、决策后提交计划；同时自带一个深色中文 Web 仪表盘，可实时查看地图、单位、资源、战斗日志、历史趋势，并在运行中热调整全部策略参数。

> **项目状态：已归档（2026-12-07）。** 上游 Arena Hero 于 2026-12-05 整站停服（502→521），线上实例已下线并清理。完整交付范围、运行实绩与复盘见 [PROJECT_SUMMARY.md](PROJECT_SUMMARY.md)；代码冻结在 `auto` 分支 `8b7ac56`，测试 988 全绿。

- ⚡ **事件驱动**：WebSocket 长连接，非轮询；每 Tick 收到状态后即决策提交
- 🗺️ **实时仪表盘**：平移缩放 SVG 地图 + 分队卡片 + 趋势图 + 分类战斗日志
- 🔥 **热加载配置**：仪表盘保存的配置在下一个 Tick 即时生效，无需重启战术进程
- 🧠 **持久记忆**：矿点、敌人踪迹、战报统计跨 Tick、跨重启保留
- 🐳 **单容器部署**：战术进程与仪表盘同容器运行，状态落在 Docker volume 上
- 🔐 **令牌鉴权**：非环回请求必须携带 <code>DASHBOARD_TOKEN</code>

---

## 目录

- [它是做什么的](#它是做什么的)
- [架构总览](#架构总览)
- [项目结构](#项目结构)
- [快速开始](#快速开始)
- [配置](#配置)
- [战术行为](#战术行为)
- [Web 仪表盘](#web-仪表盘)
- [日志与统计](#日志与统计)
- [Docker 部署](#docker-部署)
- [单 VPS 部署](#单-vps-部署)
- [测试](#测试)
- [环境变量](#环境变量)
- [技术细节](#技术细节)
- [许可证](#许可证)

---

## 它是做什么的

ArenaGame 是一个 Arena Hero 自动化玩家。它代替你：

1. **指挥经济**：自动生产工人、分配矿点、调度采集与卸货，避免蜂拥同一个矿
2. **指挥战斗**：把先锋/游侠编入守家、进攻、游击三支队伍，各自执行拦截、推进、骚扰
3. **运营核心**：按可配置的兵种目标自动补兵、修盾、必要时迁移核心
4. **实时反馈**：通过浏览器仪表盘观察对局地图、各单位行为、资源和人口趋势、战斗事件，并随时调整策略

整个系统由两个进程组成：<strong>tactic</strong>（决策大脑）和 <strong>dashboard</strong>（HTTP UI/API），二者通过共享的本地文件（JSONL 日志、配置、地图记忆、战报）松耦合通信。

---

## 架构总览

```
server ──WebSocket state──▶ SDK
        ──Turn──▶ tactic.choose_actions() ──plan──▶ SDK ──HTTP POST──▶ server
                                │
                                ├─ 写 tactic_log.jsonl (每 Tick 完整状态)
                                ├─ 写 battle_log.jsonl  (分类战斗事件)
                                ├─ 写 map_memory.json   (矿点/敌人踪迹)
                                ├─ 写 game_stats.json   (累计战报)
                                └─ 读 tactic_config.json (每 Tick 热加载)
                                        ▲
                                        │ 保存
dashboard.py ◀── HTTP ── 浏览器
   读：tactic_log.jsonl / map_memory.json / game_stats.json / battle_log.jsonl
   写：tactic_config.json / battle_log.jsonl(config 行) / waypoints.json
```

**关键设计：**

- 决策完全基于当前 Tick 的 `state`，不跨 Tick 复用控制器对象
- 仪表盘保存的配置由 tactic 进程每 Tick 检查文件变更并热加载
- tactic 与 dashboard 用跨进程文件锁（`state_io.file_lock`）并发写同一份 `battle_log.jsonl`
- 所有可变状态通过 `ARENA_DATA_DIR` 指向同一目录，Docker 挂载到 volume

---

## 项目结构

```
ArenaGame/
├── tactic.py              # 主战术脚本（核心决策逻辑，事件驱动）
├── tactic_config.py       # 策略配置字段定义、校验、热加载与原子写
├── tactic_config.json     # 运行时配置（仪表盘生成，git 忽略）
├── dashboard.py           # HTTP 服务：/api/* 状态与配置接口、/arena 静态托管、游戏 API 代理
├── game_stats.py          # 累计战报统计聚合与持久化
├── state_io.py            # 跨进程文件锁、原子写、JSONL 追加与裁剪
├── status.py              # 命令行实时状态查看器
├── replay.py              # 离线逐拍复盘：状态/动作/事件/决策/ASCII 棋盘
├── watchdog.py            # 卡死检测：update_stall_tracking 产出 stall_alert
├── docker-entrypoint.py   # 容器入口：启动 tactic + dashboard，负责退避重启/崩溃熔断/卡死看门狗/日志轮转
├── diagnose.py            # 诊断辅助脚本（本地用，git 忽略）
├── requirements.txt       # 运行依赖：arena-hero>=0.2.9,<0.3
├── requirements-dev.txt   # 开发/CI 依赖：pytest、paramiko、ruff、coverage
├── pyproject.toml         # 项目元数据 + ruff / pytest / coverage 配置
├── Dockerfile             # 单容器镜像（python:3.12-slim）
├── compose.yml            # 单服务编排 + volume + healthcheck + 日志上限
├── .dockerignore          # 构建上下文裁剪（_* 一律排除，上下文约 2–3 MB）
├── .gitattributes         # 统一 LF，二进制/锁文件例外
├── .env.example           # 本地运行环境变量模板
├── BEHAVIOR.md            # 战术行为逻辑完整说明（中文）
├── tests/                 # pytest 套件（conftest.py 负责隔离运行时数据目录）
└── deploy/                # VPS 一键部署脚本
    ├── deploy.py          #   SFTP（显式清单 + 上传体积预检）+ docker compose 一键部署
    ├── deploy_source_only.py
    ├── ssh_common.py      #   主机密钥固定（known_hosts + RejectPolicy）、TOFU、密钥/密码登录、密钥打码
    ├── .ssh_known_hosts   #   已固定的服务器主机密钥（本机生成，git 忽略）
    ├── .env.deploy.example #   部署凭据模板
    └── DEPLOYMENT.md       #   部署手册
```

**运行时产物（git 忽略）：**

| 文件 | 写入者 | 内容 |
|------|--------|------|
| `tactic_log.jsonl` | tactic | 每 Tick 完整状态快照（可达数十 MB，自动轮转） |
| `battle_log.jsonl` | tactic + dashboard | 分类战斗/配置事件（超 2 MB 自动裁剪保留 500 条） |
| `map_memory.json` | tactic | 矿点坐标 + 敌人踪迹（跨重启持久） |
| `game_stats.json` | tactic | 累计经济/生产/战斗统计（跨重启持久） |
| `waypoints.json` | dashboard | 仪表盘手动设定的单位目标点 |
| `self_destruct.json` | dashboard | 仪表盘手动自裁指令（队列，执行后清除） |
| `holds.json` | dashboard | 仪表盘驻守开关（单位原地驻守，进入射程自动攻击） |
| `tactic_play.log` | tactic | 控制台输出记录 |

---

## 快速开始

### 前置要求

- Python 3.12+（Docker 镜像即 3.12-slim）
- 一份有效的 Arena Hero API key
- （可选）Docker Engine + Compose 插件，用于容器化运行

### 本地直接运行

```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 配置环境变量
cp .env.example .env
#  编辑 .env，填入 ARENA_HERO_API_KEY 和 DASHBOARD_TOKEN

# 3. 启动战术进程（前台，Ctrl+C 会保存地图记忆并退出）
python tactic.py

# 4. 另开一个终端，启动 Web 服务（托管 /arena 控制台与 /api/*）
python dashboard.py
#  打开 http://localhost:4399/arena，填入 DASHBOARD_TOKEN 登录
```

Windows PowerShell 等价写法：

```powershell
$env:ARENA_HERO_API_KEY = "your_key"
$env:DASHBOARD_TOKEN    = "your_token"
python .\tactic.py      # 终端 1
python .\dashboard.py   # 终端 2
```

### 命令行状态查看

无需浏览器即可查看最新 Tick 的解耦状态：

```bash
python status.py
```

输出包含核心动作、可见资源、敌人数量、每个工人/先锋/游侠的位置与动作，以及卡死/振荡检测。

---

## 配置

所有可调策略参数集中在 `tactic_config.py` 的 `CONFIG_FIELDS`，分为五组：

| 组 | 字段示例 | 说明 |
|----|----------|------|
| **工人与寻路** | `worker_bfs_enabled`, `bfs_max_steps`, `avoid_backtracking`, `backtrack_penalty`, `enemy_threat_radius`, `worker_mine_max_distance` | A* 寻路开关、节点上限、回头规避、遇敌回避半径 |
| **核心** | `core_movement_enabled`, `cargo_wait_distance`, `repair_enabled`, `heal_enabled`, `peace_shield_target`, `combat_shield_target`, `resource_reserve` | 核心移动、修盾目标、生产保留金币 |
| **战斗分队** | `home_team`, `attack_team`, `kite_team`, `guerrilla_team`, `home_patrol_radius`, `home_engage_radius`, `home_engage_memory_ticks`, `home_defense_leash`, `attack_target_x/y`, `attack_mode`, `attack_retreat_radius`, `attack_march_engage_radius`, `kite_target_x/y`, `kite_mode`, `guerrilla_engage_radius`, `ranger_attack_range`, `ranger_lead_fire_enabled` | 四队名单（V1/R2 等）、守家/进攻/风筝/游击策略、守家跨区追击上限（`home_defense_leash`，默认 12，0=不限）、自动进攻撤退与行军接敌半径、游侠射程与预判 |
| **运行** | `map_save_interval_ticks` | 地图记忆落盘节奏 |
| **生产** | `target_workers`, `target_vanguards`, `target_rangers` | 各兵种目标数量（0–100） |

配置在仪表盘分区修改：战斗相关字段位于“战斗分队”，生产、工人、核心和运行字段位于“策略配置”。保存即写入 `tactic_config.json`，tactic 进程下个 Tick 自动热加载。也可通过 API 直接更新：

```bash
# 更新部分字段（合入最新磁盘配置）
curl -X POST http://localhost:4399/api/config \
  -H "Authorization: Bearer $DASHBOARD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"target_workers": 12, "enemy_threat_radius": 4}'

# 恢复全部默认
curl -X POST http://localhost:4399/api/config/reset \
  -H "Authorization: Bearer $DASHBOARD_TOKEN"
```

校验失败会返回 400 + 每个错误字段的原因；未设 `DASHBOARD_TOKEN` 时本地环回免鉴权。

---

## 战术行为

完整行为说明见 [`BEHAVIOR.md`](BEHAVIOR.md)，此处为摘要。

### 资源记忆与分配

- `_resource_memory`：跨 Tick 持久化的已知矿点坐标集，写到 `map_memory.json`
- `_enemy_memory`：跨 Tick 持久化的敌人踪迹（最近目击点），仅当友方单位确实能看到该格且格上无敌人时才清除
- `_resource_assignments`：每 Tick 重算，按最近距离把矿点分配给最近且未分配的工人，防止全队蜂拥同一矿

> **关键游戏机制**：一次采集会把工人载货槽一次性填满（携带冠军信标时容量为 2）。因此身上已带部分货物的工人**无法再采集**——服务器返回 `CARGO_FULL`，但这**不代表矿点枯竭**。脚本据此只让**空载**工人采集，任何带载工人一律回 Core 卸货。

### 单位优先级

**工人（Worker）**

| 优先级 | 条件 | 动作 |
|--------|------|------|
| 1 | 有货 + 在 Core + 仓库有空间 | DEPOSIT |
| 2 | 有货 + 不在 Core | BFS MOVE → Core |
| 3 | 无货 + 站矿点 | HARVEST（一次采满） |
| 4 | 无货 + 指派到可见矿 | BFS MOVE → 矿点 |
| 5 | 无货 + 指派到记忆矿 | BFS MOVE → 记忆矿 |
| 6 | 无货 + 无指派 | MOVE 按 UUID 旋转方向探索 |

**战斗分队**（先锋 V / 游侠 R，按稳定单位名编队，同一单位多队时优先级 守家 > 进攻 > 风筝 > 游击）

- **守家队**：拦截靠近核心的威胁，超过巡逻半径则回防，无威胁时按 UUID 分 8 方位分散巡逻
- **进攻队**：可三选一目标——进攻坐标 / 自动狩猎最近记忆敌人 / 直扑冠军信标；沿途遇敌即战
- **风筝队**：同样可三选一目标；持续远离敌方攻击范围，按上一 Tick 运动方向预判敌人进入格，先锋提前扫击、游侠预判射击；不执行人数劣势撤退或回城
- **游击队**：每个单位独立复用风筝队的射程规避、预判攻击和先锋预扫；不使用风筝队的队伍重心、协同指令或共享目标，无局部威胁时按 UUID 分散漫游

> **游戏机制**：只要单位保持移动就不会被命中，原地才会被打。因此当可见敌人在工人的 `enemy_threat_radius` 内时，工人**每 Tick 必须移动**，禁止 HARVEST/DEPOSIT/WAIT，改为朝远离敌人方向移动一格。

**核心（Core）** 按 `cargo_wait_distance` 默认 5 格内停等带矿工人卸货，无带矿工人时朝工人中心或最近矿点迁移（每 4 Tick 1 格）；按兵种目标数量生产（不足则补，达目标停止，超出不再自裁）。

### 寻路与死胡同

- 路径规划用 A*（曼哈顿启发，接口名仍为 BFS），默认最多扩展 2500 节点，可在仪表盘调整
- 死胡同识别：标记三面有墙的凸字形口袋并迭代收缩单格走廊，探索/侦察/Core 移动默认不进入这些格子（除非目标本身在其中）
- 回溯惩罚（默认 10）：避免工人在两格间振荡，又小到无路可走时仍能回头
- 寻路失败时载矿工人改用贪心回城（保留目标），空货工人仍朝目标贪心一步避免 goal/explore 抢路

### 游侠稳定移动预判

战术进程按敌方 UUID 保留最近 4 个连续 Tick 的位置，每次开火时预测目标下一格，并在下一 Tick 对照 `SHOT_HIT`/`SHOT_MISSED`。只有连续三步同方向、每步一基数格的「稳定移动」目标且预测格满足射程/八向直线/障碍检查时，才标记为 `eligible` 并把预测格传给 SDK 的 `expected_cell`。累计候选/正确/错误/未知及理论挽回伤害写入 `game_stats.json` 的 `shot_prediction`。`ranger_lead_fire_enabled` 默认开启，面板可随时关闭恢复纯影子模式。

---

## Web 控制台（/arena）

`dashboard.py` 是零第三方依赖的 HTTP 服务（默认端口 **4399**）：提供 `/api/*` 状态与配置接口、把 `/api/v1/*` 用服务端密钥代理到游戏 API、并托管 `web/`（React + Vite，构建产物 `web/dist`）的 `/arena` 控制台。

原先服务端渲染的那套单文件面板（`generate_html()` + 内嵌 CSS/JS）已于 2026-10-11 下线：`/` 现在直接跳转 `/arena`，`/dashboard` 返回 404。下列视图由 arena 控制台承担。

### 主要视图

- **地图舞台**：平移缩放 SVG，显示核心、工人、先锋、游侠、敌人（按兵种细分）、敌人踪迹、墙、可见/记忆矿、单位路径、目标、信标等。图例标签均为可点击开关，显示/隐藏对应类别，选择持久化在 localStorage
- **战斗分队卡片**：五个拖拽列（待命池 / 守家 / 进攻 / 风筝 / 游击）和守家、进攻、风筝、游击、通用参数组；拖拽与参数修改先形成草稿，点击“保存修改”后统一生效。进攻队与风筝队只显示各自当前模式需要的字段
- **策略配置面板**：生产需求及工人、核心、运行参数，含范围校验；不会隐式修改战斗分队
- **战报统计面板**：经济（采集/卸货/效率）、生产（各兵种生产/自裁/阵亡）、战斗（攻击/命中/命中率/参与击杀）、移动，每单位明细
- **历史趋势**：资源、人口、敌人三图，窗口按时间可选（最近 10 分钟 / 30 分钟 / 1 小时），横轴按真实墙钟时间排布，选择持久化
- **战斗日志面板**：分类日志（发现 / 击杀 / 被击败 / 战斗 / 经济 / 配置 / 异常）按标签筛选，可加时间窗口（最近 10 分钟 / 30 分钟 / 1 小时 / 6 小时 / 自定义分钟数 / 全部），选择持久化

### 主要 API 路由

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/login` | 用 token 换 cookie（无须鉴权） |
| GET  | `/api/state` | 轻量状态探针（ok/tick）；完整状态加 `?full=1` |
| GET  | `/api/config` | 当前策略配置 |
| POST | `/api/config` | 合并更新配置（原子写 + 校验） |
| POST | `/api/config/reset` | 恢复全部默认 |
| GET  | `/api/teams` | 分队配置 + 可编队战斗单位 |
| POST | `/api/teams` | 更新分队名单与设置 |
| GET  | `/api/trends?seconds=N` | 最近 N 秒内的趋势数据点序列（时间过滤） |
| GET/POST | `/api/waypoints` | 手动单位目标点 |
| GET | `/api/holds` | 驻守单位列表（名称数组） |
| POST | `/api/hold/set` | 让某单位进入驻守模式（原地驻守，射程内自动攻击） |
| POST | `/api/hold/clear` | 解除某单位驻守，恢复程序行动 |
| POST | `/api/unit/self_destruct` | 手动自裁某单位 |

### 鉴权

设置 `DASHBOARD_TOKEN` 后，非环回请求必须携带该 token（cookie / `Authorization: Bearer` / `?token=`）。来自 `127.0.0.1` 的环回请求放行，供容器 healthcheck 使用；部署冒烟测试走 docker-proxy（源地址是网桥网关，不算环回），因此仍显式带 Bearer 头。未设 token 时鉴权关闭（仅本地开发用）。

---

## 日志与统计

### 控制台输出（每 Tick 一行）
```
tick=35060 core=MOVE_RIGHT res=9/45 pop=9 workers=7 enemies=0 resources_visible=1 memory=1
```

### JSONL 日志 `tactic_log.jsonl`
每 Tick 完整状态：Tick、时间戳、Core 状态（含移动方向/进度/目的地）、资源/容量/人口、所有单位位置货物 HP、动作指令、目标与规划路径、可见敌人（敌方 Core 含盾/状态/移动字段）、矿点、上 Tick 解析事件、决策与提交耗时。

日志格式版本 4，事件保留 `target`/`target_name`、`values`（damage/hp/targets_hit/amount 等，超 512B 截断）、`resolved_tick`；每拍另有 `decisions`（进攻撤退判定输入/输出、守家追击 leash、sweep-fuse、waypoint-stuck）、`config_rev`/`config_changed`/`config_delta`、`auto_target_candidates`/`kite_target_candidates` 和 `guerrilla_decisions`。文件超 `ARENA_LOG_MAX_MB`（默认 20）自动轮转，最多保留 3 个备份。

离线复盘：`python replay.py --from 646385 --to 646436 --file _review/tactic_log.jsonl`；加 `--board` 画逐拍棋盘，`--unit V12` 只看单个单位，`--json` 输出原始记录。

### 战斗日志 `battle_log.jsonl`
分类事件，由 tactic（发现/解析事件，以及提交成功后的风筝接敌 Tick 汇总）与 dashboard（配置/分队改动）并发写入，用 `file_lock` 串行化，超 2 MB 自动裁剪保留最新 500 条。事件行除 `msg` 外还带 `event`/`resolved_tick`/`actor`/`target`/`pos`/`values` 结构化列，面板仍只读 `tick/ts/cat/msg`；精确复盘以 `tactic_log.jsonl` 为准。

### 战报统计 `game_stats.json`
每 Tick 从解析事件聚合累计：经济、生产、战斗命中率、移动、游侠预判准确度，跨重启保留，面板渲染。每单位明细按稳定名跟踪（阵亡后显示「已阵亡 · 生前攻 N 中 N」）。

---

## Docker 部署

仓库自带 `Dockerfile` 与 `compose.yml`，把 tactic + dashboard 跑进同一容器，可变状态落在 `arena-game-runtime` volume。

```bash
# 1. 准备 .env（同 .env.example）
cp .env.example .env
# 填入 ARENA_HERO_API_KEY、DASHBOARD_TOKEN

# 2. 构建并后台启动
docker compose up --build --detach
docker compose ps            # 应见 0.0.0.0:4399->4399/tcp
docker compose logs --follow app

# 3. 访问（非环回需带 token）
curl -i http://localhost:4399/ -H "Authorization: Bearer $DASHBOARD_TOKEN"
```

容器特性：

- 非 root 用户 `arena`（uid 10001）运行，`no-new-privileges`
- `docker-entrypoint.py` 守护 tactic 进程：指数退避（2→4→8→16→30s 封顶）+ 崩溃计数，10 分钟内非零退出超过 `TACTIC_MAX_CRASHES`（默认 10）次就退出容器，交给 `restart: unless-stopped` 重启；`tactic_log.jsonl` 超过 `TACTIC_STALL_SECONDS`（默认 180s）没有新写入时会 SIGTERM/SIGKILL 掉 tactic 并走重启流程
- `tactic_play.log` 在打开前按 `PLAY_LOG_MAX_MB`（默认 20）轮转，保留 2 份备份；容器 stdout 另由 compose 的 `logging: json-file`（10m × 3）兜底
- healthcheck 命中环回 `/api/health`（timeout 8s、start_period 60s，避免冷加载 `map_memory` 时误判）；`/api/state` 为轻量 tick 探针
- `stop_grace_period: 20s` 给 tactic 留时间保存地图记忆
- runtime volume 备份与恢复见 [单 VPS 部署](#单-vps-部署)

---

## 单 VPS 部署

`deploy/` 下提供一键 SFTP + docker compose 部署。完整步骤见 [`deploy/DEPLOYMENT.md`](deploy/DEPLOYMENT.md)。

```bash
cp deploy/.env.deploy.example deploy/.env.deploy
# 填入 DEPLOY_HOST / DEPLOY_USER（建议非 root）/ DEPLOY_KEY_PATH 或 DEPLOY_PASSWORD
# 以及 ARENA_HERO_API_KEY / DASHBOARD_TOKEN

pip install -r requirements.txt -r requirements-dev.txt
python deploy/deploy.py
```

脚本会：先打印**上传清单**（文件数 + 体积，只上传 `deploy/deploy.py` 里显式列出的清单，不再整树遍历，单次约 2–3 MB）→ SFTP 上传 → 远端写入 `.env`（控制台只打印打码后的值）→ `docker compose up --build --detach` → 冒烟测试 `/`、`/api/health`、`/api/state`（后两者要求 JSON 里 `"ok": true`，`/api/health` 返回 503 只告警不判失败，表示「容器起来了但机器人还没开始 tick」）。

**安全须知**：

- 部署走未加密 HTTP，全靠 `DASHBOARD_TOKEN` 把关（连查看仪表盘都需要令牌）。强烈建议在云防火墙/安全组把 TCP 4399 限制到可信来源 IP 或 VPN。
- SSH 主机密钥现在会被**固定校验**：首次连接新服务器时脚本拒绝并打印 SHA256 指纹与操作提示；核对无误后带 `DEPLOY_TRUST_NEW_HOST=1` 再跑一次即写入 `deploy/.ssh_known_hosts`（git 忽略、本机保存）。之后密钥一旦变化（服务器重装或中间人）会直接拒绝，不会静默接受。
- 优先用密钥登录（`DEPLOY_KEY_PATH` + 可选 `DEPLOY_KEY_PASSPHRASE`），密码登录（`DEPLOY_PASSWORD`）继续可用。`DEPLOY_USER` 留空会回退到 `root` 并打印告警，建议换成有 docker 权限的普通账号。
- 令牌/密钥在控制台输出中一律打码（`abc...yz`），不会再像以前那样把 `Authorization: Bearer <token>` 的命令原样打印。

---

## 测试

```bash
pip install -r requirements.txt -r requirements-dev.txt
python -m pytest
```

- `tests/test_tactic_config.py`：配置字段、校验、迁移、热加载
- `tests/test_log_schema_v4.py`：日志 v4 事件字段、决策快照、配置版本、battle_log 结构化列、replay 兼容性
- `tests/test_regressions.py`：行为回归，**610 个用例方法 / 约 1.3 万行**，覆盖寻路、死胡同、采集、卸货、回避、分队等
- `tests/conftest.py`：autouse 的 session 级 fixture，把 `ARENA_DATA_DIR` 指到临时目录，套件不再往仓库根写 `tactic_log.jsonl` / `game_stats.json` / `*.lock`

完整套件约 880 个用例，本地约 15 秒跑完。CI（`.github/workflows/ci.yml`）在 Python 3.12 上依次跑 `ruff check .` 与 `python -m pytest`，另有独立的 `web` job（`npm ci` → lint → test → build）。ruff 规则集与已知技术债见 `pyproject.toml`。

---

## 环境变量

| 变量 | 必需 | 说明 |
|------|------|------|
| `ARENA_HERO_API_KEY` | ✅ | Arena Hero API key（vps 上若未设，容器跳过 tactic 仅起 dashboard） |
| `DASHBOARD_TOKEN` | ✅* | 仪表盘鉴权令牌；空则鉴权关闭，仅本地用 |
| `ARENA_DATA_DIR` | 否 | 可变状态目录（Docker 指向 `/app/runtime` volume） |
| `ARENA_LOG_MAX_MB` | 否 | `tactic_log.jsonl` 轮转阈值 MB，默认 20 |
| `PLAY_LOG_MAX_MB` | 否 | `tactic_play.log` 轮转阈值 MB，默认 20（保留 2 份备份） |
| `TACTIC_MAX_CRASHES` | 否 | 10 分钟内 tactic 非零退出次数上限，默认 10，超过则容器退出交给 Docker 重启 |
| `TACTIC_STALL_SECONDS` | 否 | `tactic_log.jsonl` 无新写入的卡死阈值秒数，默认 180 |
| `HOST` / `PORT` | 否 | 仪表盘监听，默认 `0.0.0.0:4399` |

日志一律走 stdout / `tactic_play.log`，**没有** `LOG_LEVEL` 之类的日志级别开关（历史配置项已删除）。

部署专用（`deploy/.env.deploy`）：`DEPLOY_HOST`、`DEPLOY_PORT`、`DEPLOY_USER`、`DEPLOY_KEY_PATH`、`DEPLOY_KEY_PASSPHRASE`、`DEPLOY_PASSWORD`、`DEPLOY_TRUST_NEW_HOST`、`DEPLOY_REMOTE_BASE`、`APP_PORT`。

---

## 技术细节

- **零前端框架（Python 侧）**：`dashboard.py` 只用标准库 `http.server` 起服务，提供 `/api/*` 与把 `/api/v1/*` 代理到游戏 API 的接口，并托管 `web/dist`（React + Vite 构建产物）的 `/arena` 控制台；原先内联 HTML/CSS/JS 的服务端渲染面板已下线
- **跨进程文件锁 `state_io.file_lock`**：Linux 用 `fcntl.flock`，Windows 用 `msvcrt.locking`；tactic 与 dashboard 并发写 `battle_log.jsonl` / `tactic_config.json` 时串行化
- **原子写 `atomic_write_text`**：临时同名文件 + `os.replace`，避免写一半的配置被读到
- **流式反向读日志 `_iter_log_lines_reverse`**：按块从尾部读 JSONL，不在内存装载整个（可达数十 MB 的）日志，dashboard 与 `status.py` 共用
- **稳定对象命名**：核心 `C1`、工人 `W1...`、先锋 `V1...`、游侠 `R1...`、敌人 `E1...`，按首次出现顺序与 UUID 绑定，不随列表顺序变化；地图里不同颜色绘制各工人路线（实线=完整 BFS，虚线=单步回退/短期规划，圆环=目标格）

---

## 许可证

仓库目前未附带许可证文件；如需复用代码请自行与作者确认授权。`arena-hero` SDK 的许可以其实际条款为准。
