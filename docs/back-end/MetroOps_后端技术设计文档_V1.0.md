# MetroOps 后端技术设计文档

> 项目：MetroOps 地铁列车运行监测平台  
> 项目编号：MOPS-2026-001  
> 版本：V1.0（精简版）  
> 依据：《MetroOps 产品需求文档（PRD）V1.0》  
> 技术栈：Java、Spring Boot、MySQL

---

## 1. 文档概述

### 1.1 目的

本文档用于指导 MetroOps 一期后端开发，明确系统架构、模块职责、数据库模型、核心业务流程、接口边界及实时模拟方案。

### 1.2 建设范围

- 用户登录、首次登录修改密码及角色权限。
- 线路、车站、列车、运营计划等基础数据录入。
- 列车状态管理、基地与列车关系、批量出车。
- 模拟设备报文生成。
- 列车经纬度计算、设备信号状态及异常判断。
- WebSocket 实时推送
- 保留最近 60 秒速度数据。

一期不接入真实列车设备，不建设基础数据维护页面、检修任务流程及多线路管理。

---

## 2. 技术架构

### 2.1 技术选型

| 分类 | 技术 | 说明 |
|---|---|---|
| 语言 | Java 17 | 后端开发 |
| 框架 | Spring Boot 3.x | 应用框架 |
| Web | Spring MVC | REST 接口 |
| 实时通信 | Spring WebSocket | 实时状态推送 |
| ORM | MyBatis-Plus | 数据访问 |
| 数据库 | MySQL 8.0 | 基础及业务数据持久化 |
| 安全 | Spring Security、BCrypt | 认证、授权及密码哈希 |


### 2.2 系统架构
![列车模拟引擎](./images/列车模拟引擎.png)

```mermaid
flowchart TB
    FE[前端]
    API[REST API]
    WS[WebSocket]
    AUTH[认证授权]
    BIZ[业务服务]
    SIM[模拟引擎]
    PROC[报文处理与状态计算]
    POS[位置计算]
    DB[(MySQL)]
    CACHE[实时状态内存缓存]

    FE --> API
    FE <-->|实时推送| WS
    API --> AUTH
    API --> BIZ
    BIZ --> DB
    SIM --> PROC
    PROC --> POS
    PROC --> CACHE
    CACHE --> WS
    WS --> FE
```

### 2.3 应用分层

| 层次 | 职责 |
|---|---|
| Controller | 接收请求、参数校验、返回响应 |
| Application / Service | 业务编排、事务控制、业务规则 |
| Domain | 列车状态机、模拟算法、位置计算等领域逻辑 |
| Repository / Mapper | 数据访问 |
| Infrastructure | WebSocket、调度器、配置及日志 |

### 2.4 部署方式

一期采用单体 Spring Boot 应用、单实例部署。模拟运行上下文、列车最新状态和速度历史保存在 JVM 内存中；用户、基础档案和业务操作记录保存在 MySQL。


---

## 3. 核心状态与规则

### 3.1 列车业务状态

| 状态 | 枚举 | 说明 |
|---|---|---|
| 备用 | STANDBY | 可参与出车分配 |
| 运营中 | IN_SERVICE | 已分配车次 |
| 检修 | MAINTENANCE | 不可参与出车 |

状态流转：

```mermaid
stateDiagram-v2
    [*] --> STANDBY
    STANDBY --> IN_SERVICE: 出车成功（已安排车次）
    IN_SERVICE --> STANDBY: 列车到站
    STANDBY --> MAINTENANCE: 设置检修
    MAINTENANCE --> STANDBY: 恢复备用
```

只有备用列车可以出车；列车到站后自动恢复备用。检修项存放在基地与列车关系表中，切换为备用时清空。

### 3.2 设备信号状态

| 状态 | 枚举 | 判定 |
|---|---|---|
| 在线 | ONLINE | 最近 30 秒内收到有效报文 |
| 中断 | INTERRUPTED | 已进入报文发送阶段，超过 30 秒未收到有效报文 |
| 离线 | OFFLINE | 未到发车时间，或终点停留结束 1 分钟后 |

设备信号状态与列车业务状态、运行状态分别维护。信号中断时保留最后一次有效数据。

### 3.3 其他枚举

| 字段 | 字段说明 | 枚举 / 规则 |
|---|---|---|
| direction | 列车运行方向 | UP（往光达方向）/ DOWN（往龙虎岭方向） |
| operationStatus | 列车当前运行状态 | RUNNING（运行中）/ DWELLING（停站中） |
| drivingMode | 列车驾驶模式 | ATO（自动驾驶）/ ATP（列车自动防护）/ MANUAL（人工驾驶） |
| doorOperationStatus | 整列车车门状态指令，用于控制各车厢车门开闭 | OPEN（开门）/ CLOSED（关门） |
| doorStatus | 单扇车门的实际状态 | OPEN（打开）/ CLOSED（关闭） |
| stationType | 车站类型 | NORMAL（普通站）/ TRANSFER（换乘站）/ NOT_OPEN（未开通站） |
| airConditioningLevel | 车厢空调运行档位 | 0（关闭）/ 1（低）/ 2（中）/ 3（高） |


> 拥挤等级按最大车厢拥挤指数计算：0～20 空闲、21～50 适中、51～80 较拥挤、81～100 拥挤。

---

## 4. 数据库设计

### 4.1 设计约定

- MySQL 8.0、InnoDB、`utf8mb4`。
- 主键建议使用 `INT`；业务标识使用独立字符串字段。
- 业务表统一维护 `created_at`、`updated_at`。
- 基础数据通过初始化 SQL 预置，一期不提供基础数据增删改页面。
- 实时遥测数据及速度历史暂存内存。

### 4.2 表结构概览

| 表名 | 用途 | 主要字段 |
|---|---|---|
| `sys_user` | 用户 | mobile、password_hash、role、first_login、enabled |
| `metro_line` | 线路 | line_id、line_code、line_name |
| `metro_station` | 车站 | station_id、line_id、station_name、sort_no、station_type、longitude、latitude、remark |
| `metro_train` | 列车 | train_id、train_no、line_id、car_count、train_status |
| `metro_operation_plan` | 运营计划 | trip_no、line_id、direction、departure_time、arrival_time、start_station_id、terminal_station_id、sort_no |
| `metro_section_track` | 区间轨迹 | line_id、direction、start_station_id、end_station_id、track_points、total_distance |
| `metro_depot` | 列车基地 | depot_id、depot_name、longitude、latitude |
| `metro_depot_train` | 基地与列车关系 | depot_id、train_id、maintenance_item |
| `metro_dispatch_record` | 出车批次 | batch_no、simulated_start_time、status、operator_user_id |
| `metro_dispatch_train` | 出车分配明细 | dispatch_id、plan_id、train_id、dispatch_status、actual_start_time、actual_end_time |

### 4.3 关键约束与索引

**用户表 `sys_user`**
- `mobile` 唯一；`password_hash` 保存 BCrypt 哈希。
- `role`：`USER` / `DISPATCHER`。
- `first_login` 标识是否需要首次改密。

**车站表 `metro_station`**
- `station_id` 唯一。
- `(line_id, sort_no)` 建议建立唯一索引。
- 经纬度使用 GCJ-02 坐标。

**列车表 `metro_train`**
- `train_id`、`train_no` 唯一。
- 一期共 60 辆，编号 020001～020060，编组数固定为 6。
- `train_status` 只表示业务状态，不存储设备在线状态。

**运营计划表 `metro_operation_plan`**
- `trip_no` 唯一。
- 建议增加 `direction`、`sort_no`，用于确定运行方向和出车顺序；需结合实际计划数据确认。

**区间轨迹表 `metro_section_track`**
- 每个相邻站点区间按方向存储一条轨迹。
- `(line_id, direction, start_station_id, end_station_id)` 建议建立唯一索引。
- `track_points` 使用 JSON 保存有序 GCJ-02 坐标点；`total_distance` 单位为米。
- 应用启动时加载轨迹并预计算累计距离。

轨迹数据示例：

```json
[
  {"seq": 1, "longitude": 112.9000000, "latitude": 28.2000000},
  {"seq": 2, "longitude": 112.9010000, "latitude": 28.2010000}
]
```

**基地与列车关系表 `metro_depot_train`**
- 每辆列车唯一关联一个基地。
- `maintenance_item` 保存检修项，备用列车为空。
- 各基地列车数量尽量均分。

**出车记录表**
- `metro_dispatch_record` 保存一次出车批次。
- `metro_dispatch_train` 保存批次内运营计划与列车的分配关系。
- 建议对 `(dispatch_id, plan_id)`、`(dispatch_id, train_id)` 建立唯一索引。

---

## 5. 核心业务设计

### 5.1 登录与权限

1. 根据手机号查询用户并校验 BCrypt 密码。
2. 登录失败统一提示“账号名或密码错误”。
3. 首次登录用户必须修改密码，未完成修改前禁止访问业务接口。
4. 密码长度 8～20 位，至少包含数字、英文字母中的两种；新密码不得为 `000000`。
5. 普通用户仅可查询；调度员可执行列车状态切换和出车操作。
6. 后端必须校验权限，不能仅依赖前端控制按钮显示。

认证凭证采用 JWT 或 Session/Cookie 均可，但 REST 与 WebSocket 必须统一认证方案。

### 5.2 列车状态切换

- 检修转备用：校验当前状态为 `MAINTENANCE`，更新为 `STANDBY` 并清空检修项。
- 备用转检修：校验当前状态为 `STANDBY` 且检修项非空，更新状态及检修项。
- 使用带原状态条件的更新语句或行锁处理并发；状态已变化时返回业务错误。
- 运营中列车是否允许人工切换状态，PRD 未定义，建议禁止。

### 5.3 批量出车

```mermaid
flowchart TD
    A[调度员发起出车] --> B{是否存在运营中列车}
    B -->|是| C[拒绝出车]
    B -->|否| D[读取运营计划及备用列车]
    D --> E{备用车数量是否足够}
    E -->|否| F[返回数量不足]
    E -->|是| G[创建出车批次并分配列车]
    G --> H[更新列车状态为运营中]
    H --> I[初始化模拟上下文]
    I --> J[按计划发车时间启动模拟]
```

实现要求：

- 整个分配过程使用数据库事务。
- 同一时刻只允许一个有效出车批次；通过数据库锁或条件更新防止并发出车。
- 备用列车按 PRD 规定的“距离始发站最近”原则分配。
- 分配成功后写入批次及分配明细，并将列车状态更新为 `IN_SERVICE`。
- 备用车不足或任一分配失败时整体回滚，不允许部分出车。

### 5.4 模拟时钟

PRD 要求出车后系统时间切换为首个车次的发车时间。实现时不修改服务器系统时间，而是维护独立模拟时钟：

```text
simulatedNow = simulatedStartTime + (当前真实时间 - realStartInstant)
```

默认按 1:1 速率推进。到达车次计划发车时间后启动对应列车模拟；到达终点后继续发送 60 秒报文，再停止发送并恢复备用状态。

### 5.5 模拟设备报文

每辆列车独立维护模拟上下文，至少包含：

- 列车、设备及出车批次标识；
- 运行方向、当前站、下一站、区间累计距离；
- 速度、运行状态、驾驶模式；
- 整列车车门指令、紧急制动状态；
- 6 节车厢及每节 4 扇车门状态；
- 最近报文时间、中断状态、终点到达时间。

处理流程：

1. 调度器每秒触发一次。
2. 推进每辆列车的运行状态并生成报文。
3. 校验报文结构、必填字段、枚举及列车/设备标识。
4. 校验报文时间，重复或过期报文不得覆盖新状态。
5. 计算位置、信号状态、拥挤等级及车门异常。
6. 更新实时状态和速度历史。
7. 通过 WebSocket 推送最新状态。

单辆列车处理异常应单独记录，不得中断其他列车。

### 5.6 运行与车厢模拟规则

| 场景 | 处理规则 |
|---|---|
| 区间运行 | 速度围绕目标值小幅波动，距离递增 |
| 进站 | 逐步减速 |
| 停站 | `DWELLING`，速度为 0，位置固定在停靠站 |
| 出站 | 关门后切换至新区间，距离重新累计，速度逐步增加 |
| 终点站 | `nextStationId = null`，停站期间继续发送报文 |
| 终点结束 | 终点停留满 60 秒后停止报文，业务状态恢复备用 |

其他约束：

- `currentStationId` 表示当前运行区间起点站；停站时表示当前停靠站。
- `nextStationId` 表示当前运行区间终点站；终点站为空。
- 拥挤指数范围 0～100，单次变化建议不超过 10。
- 空调风速档位为 0～3，不要求每秒变化。
- 车门只在合理的停站开关门节点变化。
- 单扇车门状态与 `doorOperationStatus` 不一致时，判定车门异常。
- 列车拥挤指数取 6 节车厢中的最大值，再映射拥挤等级。

### 5.7 信号中断

最近 30 秒未收到有效报文时置为 `INTERRUPTED`，保留最后一次有效数据。恢复后继续发送报文。

PRD 未规定中断概率、持续时间及中断期间模拟位置是否继续推进，应在开发前确认。建议中断期间暂停该车模拟推进，恢复后从原上下文继续，避免位置跳变。

---

## 6. 列车位置计算

### 6.1 输入与输出

输入：`direction`、`currentStationId`、`nextStationId`、`distanceFromSectionStart`。

输出：`longitude`、`latitude`、`positionAbnormal`。

### 6.2 计算步骤

1. 根据方向和当前区间起终点获取对应轨迹。
2. 使用预计算的轨迹累计距离，定位列车距离所在的相邻轨迹点。
3. 计算插值比例：

```text
ratio = (distance - previousPointDistance)
        / (nextPointDistance - previousPointDistance)
```

4. 对相邻点经纬度分别进行线性插值，得到列车坐标。

### 6.3 边界处理

| 情况 | 处理 |
|---|---|
| 距离小于 0 | 按 0 处理并标记异常 |
| 距离超过轨迹长度 | 定位到区间终点并标记异常，不外推 |
| `nextStationId` 为空 | 使用线路终点站坐标 |
| 停站 | 使用当前停靠站坐标，速度为 0 |
| 轨迹缺失或区间不匹配 | 保留最后有效位置并标记异常 |

轨迹在应用启动时加载，预计算累计距离；运行时按方向和区间建立内存索引，使用二分查找定位轨迹点，避免每秒查询数据库。

---

## 7. 实时数据与 WebSocket

### 7.1 内存数据

| 数据 | 建议结构 |
|---|---|
| 列车模拟上下文 | `ConcurrentHashMap<trainId, TrainSimulationContext>` |
| 列车最新状态 | `ConcurrentHashMap<trainId, TrainRealtimeState>` |
| 速度历史 | `ConcurrentHashMap<trainId, Deque<SpeedSample>>` |
| 线路、车站、轨迹 | 启动加载的只读集合 |

每辆列车速度历史保留最近 60 秒、每秒一个采样点。无有效历史时返回空数组。WebSocket 断开期间，前端按 PRD 每秒补充空数据点，后端不伪造速度值。

### 7.2 持久化边界

MySQL 保存用户、基础数据、运营计划、基地关系和出车记录。模拟上下文、最新实时状态、速度历史暂存 JVM 内存。

应用重启后实时状态和速度历史会丢失；PRD 未要求重启恢复或历史回放，一期暂按此方案实现。

### 7.3 WebSocket

建议连接端点：`/ws/monitor`。

推送要求：

- 已认证用户连接后立即收到一次完整快照。
- 服务端每秒推送一次线路列车实时状态。
- 推送至少包含列车编号、设备信号状态、方向、经纬度、当前站、下一站、速度、驾驶模式、车门总体状态、紧急制动、车厢状态及异常信息。
- 推送从内存状态读取，不在推送线程逐车查询数据库。
- 慢客户端不得阻塞模拟主循环；发送失败的连接应记录并清理。
- 断线重连后直接获取最新完整快照，不要求补发断线期间的每条消息。

前端重连规则按 PRD：首次等待 3 秒；前 3 次间隔 3 秒；之后每隔 1 分钟重试，直至连接成功或离开业务页面。

---

## 8. REST API 设计

### 8.1 通用约定

接口统一使用 `/api` 前缀，响应结构建议：

```json
{
  "code": "0",
  "message": "success",
  "data": {}
}
```

时间使用带时区偏移的 ISO 8601 格式；枚举返回稳定英文值；写接口统一执行认证、权限和参数校验。

### 8.2 接口清单

| 方法 | 路径 | 说明 | 权限 |
|---|---|---|---|
| POST | `/auth/login` | 登录 | 公开 |
| POST | `/auth/change-password` | 修改密码 | 已认证 |
| POST | `/auth/logout` | 退出登录 | 已认证 |
| GET | `/auth/me` | 当前用户信息 | 已认证 |
| GET | `/lines/current` | 当前线路信息 | 已认证 |
| GET | `/lines/current/stations` | 车站列表，支持关键字 | 已认证 |
| GET | `/stations/{stationId}` | 车站详情 | 已认证 |
| GET | `/trains` | 列车列表，支持状态筛选 | 已认证 |
| GET | `/trains/summary` | 列车状态数量统计 | 已认证 |
| GET | `/trains/{trainId}` | 列车管理信息 | 已认证 |
| PATCH | `/trains/{trainId}/status` | 备用/检修切换 | 调度员 |
| POST | `/dispatch/start` | 批量出车 | 调度员 |
| GET | `/dispatch/current` | 当前批次及模拟时间 | 已认证 |
| GET | `/trains/realtime` | 全线路实时状态 | 已认证 |
| GET | `/trains/{trainId}/realtime` | 单列车实时状态 | 已认证 |
| GET | `/trains/{trainId}/speed-history` | 最近 60 秒速度数据 | 已认证 |

### 8.3 关键请求示例

登录：

```json
{
  "mobile": "13800000000",
  "password": "******"
}
```

修改密码：

```json
{
  "oldPassword": "******",
  "newPassword": "******",
  "confirmPassword": "******"
}
```

列车状态切换：

```json
{
  "targetStatus": "MAINTENANCE",
  "maintenanceItem": "深度清洁"
}
```

切换为备用时清空检修项。

### 8.4 实时状态 DTO

REST 实时查询和 WebSocket 推送建议复用同一状态 DTO，核心字段如下：

| 字段 | 说明 |
|---|---|
| trainId / trainNo | 列车标识、编号 |
| trainStatus | 列车业务状态 |
| deviceStatus | 设备信号状态 |
| direction / operationStatus | 运行方向、运行状态 |
| currentStationId / nextStationId | 当前区间起点、终点站 |
| longitude / latitude | 实时经纬度 |
| distanceFromSectionStart | 区间累计距离，米 |
| speed | 速度，km/h |
| drivingMode | 驾驶模式 |
| doorOperationStatus | 整列车车门状态指令 |
| ebStatus | 紧急制动状态 |
| doorAbnormal | 是否存在车门异常 |
| crowdingIndex / crowdingLevel | 列车拥挤指数及等级 |
| positionAbnormal | 位置是否异常 |
| dataTime | 最新有效报文时间 |
| cars | 6 节车厢及每节 4 扇门状态 |
| abnormalities | 结构化异常列表 |

异常对象建议包含 `code`、`message`、`level`，避免前端解析自由文本。

---

## 9. 安全、异常与日志

### 9.1 权限矩阵

| 操作 | 普通用户 | 调度员 |
|---|---|---|
| 登录、改密、退出 | 允许 | 允许 |
| 线路、车站查询 | 允许 | 允许 |
| 列车及实时状态查询 | 允许 | 允许 |
| 列车备用/检修切换 | 禁止 | 允许 |
| 批量出车 | 禁止 | 允许 |

### 9.2 异常处理

| 场景 | 处理 |
|---|---|
| 参数或枚举非法 | 返回参数错误 |
| 未登录 | 返回 401 |
| 无操作权限 | 返回 403 |
| 业务状态不允许 | 返回明确业务错误码 |
| 列车或车站不存在 | 返回资源不存在 |
| 轨迹缺失、位置越界 | 保留最后有效位置并记录异常 |
| 单车模拟失败 | 隔离本轮单车任务并记录日志 |
| WebSocket 发送失败 | 清理失效会话，不影响模拟任务 |

### 9.3 日志

记录登录结果、密码修改、列车状态变更、出车分配、报文校验失败、位置异常、信号中断/恢复、模拟任务结束及 WebSocket 连接异常。

不得记录密码、Token 等认证凭证。

---

## 10. 性能、初始化与测试

### 10.1 容量基线

PRD 要求 60 辆列车同时运行，每辆每秒生成一条报文。每秒约处理：

- 60 条列车报文；
- 360 组车厢数据；
- 1,440 个车门状态。

建议统一调度器每秒推进全部列车，不为每辆列车创建永久线程。同一列车上下文必须避免并发推进。

### 10.2 性能措施

- 线路、车站、区间轨迹启动时加载。
- 轨迹累计距离预计算，位置插值使用二分查找。
- 实时状态和速度历史保存在内存。
- WebSocket 每秒批量推送快照。
- MySQL 不承担每秒全量遥测写入。
- 单车异常隔离，不能中断其他列车。

### 10.3 初始化数据

部署时预置：

1. 2 号线线路信息及全部车站（含未开通站）。
2. 60 辆列车，编号 020001～020060，均为 6 节编组。
3. 运营计划及运行方向。
4. 上下行区间轨迹。
5. 基地及基地与列车关系。
6. 用户及角色。

启动时校验列车数量、编号唯一性、基地关系、计划站点有效性及区间轨迹完整性。轨迹缺失时应阻止模拟功能启动。

### 10.4 配置建议

```yaml
metroops:
  simulation:
    enabled: true
    tick-interval-ms: 1000
    time-rate: 1
    signal-timeout-seconds: 30
    terminal-stop-seconds: 60
  websocket:
    endpoint: /ws/monitor
    push-interval-ms: 1000
  monitoring:
    speed-history-seconds: 60
```

### 10.5 测试重点

- 登录、首次改密、普通用户与调度员权限。
- 检修/备用状态切换及检修项清理。
- 备用车不足、并发出车、事务回滚。
- 60 辆列车每秒报文生成及 6×4 车厢/车门数据结构。
- 运行、停站、进出站、终点停留及结束状态。
- 上下行位置插值、距离越界和轨迹缺失。
- 信号中断恢复、车门异常及拥挤等级计算。
- WebSocket 鉴权、每秒推送、断线重连及慢客户端隔离。
- 连续运行至少 1 小时，检查内存、线程、连接及异常日志。

---

## 11. 待确认事项

以下内容 PRD 尚未完全明确，建议在编码前确认：

| 编号 | 事项 | 需要明确的内容 |
|---|---|---|
| Q-01 | 运营计划方向 | 是否为每个计划明确配置 UP / DOWN |
| Q-02 | 计划时间 | 是否存在跨午夜车次，模拟日期如何确定 |
| Q-03 | 出车分配 | 计划车次数量及是否每个计划分配一辆车 |
| Q-04 | 最近列车判定 | 使用基地坐标直线距离、线路里程还是预置优先级 |
| Q-05 | 基地信息 | 基地数量、名称及坐标 |
| Q-06 | 信号中断 | 中断概率、持续时间及中断期间模拟是否暂停 |
| Q-07 | 模拟时钟 | 是否支持暂停、重新出车及模拟时间重置 |
| Q-08 | 状态切换 | 是否禁止运营中列车手动切换为检修或备用 |
| Q-09 | 实时数据 | 是否接受应用重启后实时状态和速度历史丢失 |
| Q-10 | 认证方式 | JWT 或 Session/Cookie |
| Q-11 | 车门字段 | 是否保持报文字段名 `doorOperationStatus` |
| Q-12 | 终点计时 | 60 秒是否从首次进入终点停站状态开始计算 |
| Q-13 | 方向与排序 | 站点排序号正序、逆序与 UP / DOWN 的对应关系 |
| Q-14 | 轨迹数据 | 区间轨迹点来源、精度及格式 |
| Q-15 | 预置账号 | 用户手机号、角色及初始化方式 |

### 11.1 当前设计暂定假设

为形成可实施方案，本文暂按以下条件设计：

- 同一时刻只允许一个未结束的出车批次。
- 一次出车覆盖全部预置运营计划，每个计划分配一辆备用列车。
- 模拟时间按真实时间 1:1 推进。
- 实时运行态和速度历史仅保存在 JVM 内存。
- 一期单实例部署，区间轨迹按方向和相邻站点分别存储。
- 终点停留 60 秒从首次进入终点停站状态开始计算。

---

## 12. 开发顺序

| 顺序 | 模块 | 主要交付 |
|---|---|---|
| 1 | 工程基础 | Spring Boot 工程、统一响应、异常、日志、数据库连接 |
| 2 | 基础数据 | 表结构、初始化 SQL、线路/车站/列车/计划查询 |
| 3 | 认证授权 | 登录、改密、角色权限 |
| 4 | 列车管理 | 状态切换、基地关系、批量出车 |
| 5 | 模拟引擎 | 模拟时钟、运行状态机、报文生成 |
| 6 | 数据处理 | 报文校验、状态计算、位置计算、异常判断 |
| 7 | 实时监测 | 实时查询、速度历史、WebSocket 推送 |
| 8 | 联调验收 | 60 辆模拟、异常场景、性能及稳定性测试 |

---

## 13. 设计总结

一期采用 Spring Boot 单体分层架构，MySQL 保存用户、基础档案和出车业务数据；模拟引擎按秒推进列车运行状态，完成报文生成、校验、位置计算及异常判断；实时状态和最近 60 秒速度历史暂存 JVM 内存，通过 WebSocket 每秒推送。

开发前优先确认第 11 章事项，尤其是运营计划方向、基地距离规则、信号中断策略和模拟时钟生命周期。
