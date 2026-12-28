## Redis Session 配置

本驱动是 think-core 依赖包内的驱动：qs_cmf 安装后路径为
`vendor/tiderjian/think-core/src/Library/Think/Session/Driver/Redis.class.php`
（composer 依赖 `tiderjian/think-core`；上游 quansitech/think-core 仓库内对应
`src/Library/Think/Session/Driver/Redis.class.php`，类 `Think\Session\Driver\Redis`，
依赖 ext-redis）。以下配置键与缺省均以该文件 `resolveConfig()`/`resolveTtl()` 实物为准。

### 默认行为

框架默认配置中 `SESSION_TYPE` 为空、`SESSION_OPTIONS` 为空数组；`session()` 仅在
`SESSION_TYPE` 非空时才安装自定义 save handler，即默认使用 PHP 原生 files 驱动。
未做任何 Redis 配置时行为与改造前完全一致。

### 启用方式与完整示例

在应用 `config.php` 中二选一启用（两者等价，勿同时写两套键）：

```php
// 方式一：经 SESSION_OPTIONS 的 type 键（session() 读取后置 SESSION_TYPE）
'SESSION_OPTIONS' => array('type' => 'redis'),
// 方式二：直接写 SESSION_TYPE
// 'SESSION_TYPE' => 'redis',

'SESSION_REDIS' => array(
    'host'     => 'redis',   // 见下方缺省表
    'port'     => 6379,
    'password' => '',        // 无口令时留空（等价不认证）
    'db'       => 2,
    'prefix'   => 'sess:',
    'timeout'  => 2,
    'ttl'      => 1440,
),
```

启用 `SESSION_OPTIONS` 时，其 `name`/`expire`/`path`/`domain` 等其它键仍由 `session()` 的
既有逻辑处理（cookie 名与生命周期等），不受本驱动影响。

### 可配键清单与缺省

连接配置二选一：`SESSION_REDIS` 数组优先（逐键，数组值非空、非 null 时生效；数组中写空
字符串等于不写，会回落到平铺键/默认值）。平铺键为等价写法，清单如下：

| `SESSION_REDIS` 数组键 | 平铺键 | 缺省 |
| --- | --- | --- |
| `host` | `SESSION_REDIS_HOST` | `127.0.0.1`（容器网络内常用服务名 `redis`） |
| `port` | `SESSION_REDIS_PORT` | `6379` |
| `password`（别名 `auth`） | `SESSION_REDIS_PASSWORD`（或 `SESSION_REDIS_AUTH`） | `''`（不认证；密码或 `user` 任一非空即发起认证，`user` 非空走 `auth(array(user, 密码))`，条件见 `Redis.class.php:188`） |
| `user`（别名 `username`） | `SESSION_REDIS_USER` | `''` |
| `db`（别名 `database`/`database_index`） | `SESSION_REDIS_DB` | `0` |
| `prefix` | `SESSION_REDIS_PREFIX` | `sess:` |
| `timeout` | `SESSION_REDIS_TIMEOUT` | `2`（秒，连接超时） |
| `ttl`（别名 `expire`） | `SESSION_REDIS_TTL` | `0`（见 TTL 说明） |

密码只应通过环境变量/配置文件注入，文档示例不出现真实口令；目标 Redis 无口令时
`password` 留空即可（平铺写法下 `SESSION_REDIS_AUTH` 留空同义）。配置 ACL 用户名
（`user` 非空）走 `auth(array(user, password))`，需 phpredis ≥ 5.3.0，低版本
`open()` 失败（fail-loud）。

### TTL 优先级与两套键注意

TTL（单位秒）在 `resolveTtl()` 中按以下优先级解析：

1. ttl 配置非空：`SESSION_REDIS['ttl']`（或别名 `['expire']`）优先于平铺 `SESSION_REDIS_TTL`；
2. `SESSION_EXPIRE` 配置；
3. ini `session.gc_maxlifetime`（注意：`SESSION_OPTIONS['expire']` 会在 `session()` 初始化时
   写入该 ini，故它间接参与第 3 级，并决定 cookie 生命周期）；
4. 仍不大于 0 时按 `1440`。

注意：

- **两套键勿同写 ttl**：`SESSION_REDIS` 数组与平铺 `SESSION_REDIS_TTL` 同写时数组优先、
  平铺值被遮蔽，不易察觉实际生效值。同一配置项只写一种写法；其余项同样建议二选一完整
  写一种。
- **ttl=0 是"未设置"哨兵，不是永不过期**：ttl 配置为 0/未设时按上述优先级继续回落，
  最终 ≤0 按 1440 处理。若需要任意确定的 TTL，请显式写正整数（如示例中的 `1440`）。

### 键命名、滑动过期与 GC

- **键命名**：`<prefix><sessionID>`（缺省前缀 `sess:`，如示例的 `sess:<sessionid>`），
  写入所配 Redis db。
- **滑动过期**：每次 `write()` 都以 `SETEX <键> <TTL> <session 数据>` 写入并刷新过期时间，
  活跃会话不断续命；到期键由 Redis 自身按 TTL 淘汰。例外：运行期读失败置位后，同请求结束时的 `write()` 会跳过 `SETEX`，既不刷新 TTL 也不滑动过期——既有键的剩余 TTL 原样保留（见故障语义）。
- **GC**：`gc()` 为 no-op 并返回 true（与 Memcache 驱动一致），不扫描不删除，过期回收
  完全依赖 Redis 的 TTL 机制；`destroy()` 即按 `<prefix><sessionID>` 删除键（DEL）。
- **序列化兼容**：驱动原样保存 PHP session 引擎传入的序列化字符串（取决于
  `session.serialize_handler`，PHP 默认 `php`），与原生 files 驱动逐字节兼容，同一
  session id 在两驱动下可互读；切换驱动瞬间，在另一驱动里无对应键的旧 session id 按
  新会话处理。

### 故障语义

驱动失败时 `open()` 返回 false 并写 `error_log`，`session_start()` 明确失败，**不静默回落
到原生 files**，避免多机部署时数据分叉到两套存储。换言之，**Redis 不可用即会话整体
失败**，这是有意设计（正确性优先），启用前须先完成下方检查点。

日志统一以关键字 `[ThinkSessionRedis]` 开头，典型文案（均以驱动实物为准）：

| 场景 | 日志示例 |
| --- | --- |
| ext-redis 缺失（未加载扩展且无 `Redis` 类） | `[ThinkSessionRedis] ext-redis is not available, cannot start redis session` |
| 连不上（connect 返回假） | `[ThinkSessionRedis] connect failed: redis:6379` |
| 连接/认证过程抛异常 | `[ThinkSessionRedis] connect failed: redis:6379 - <异常信息>` |
| select db 失败 | `[ThinkSessionRedis] select db failed: redis:6379 db=2` |
| 读/写/销毁/关闭异常 | `[ThinkSessionRedis] read failed: ...`、`write failed: ...`、`destroy failed: ...`、`close failed: ...` |
| 运行期读失败后跳过回写 | `[ThinkSessionRedis] write skipped after read failure, existing session data preserved`（同请求 `write()` 跳过 SETEX、返回 true：既有会话保留，本请求改动不保存） |

连不上与认证抛错归入同一行 `connect failed`；select 失败单独一行；`close()` 失败只记日志
仍返回 true。运维告警应订阅 PHP `error_log` 中的 `ThinkSessionRedis`，且须单独告警运行期
`read failed` 与 `write skipped after read failure, existing session data preserved`，
不能只看 open 失败。运行期读失败的现行语义（以 `Redis.class.php` 合并后实物为准）：
`read()` 在 `ensureHandle()` 失败（第 92 行）或 `get()` 抛异常（第 98 行）时置 `$readFailed=true`
并返回空串（`get()` 异常时另记 `[ThinkSessionRedis] read failed` 日志）；同一请求结束时
`write()` 见该标志为真即跳过 SETEX，记 `[ThinkSessionRedis] write skipped after read failure, existing session data preserved`
并返回 true——既有会话数据原样保留、不被空负载覆盖，本请求内的 session 改动则不落盘。
标志在 `open()`（第 64 行）、`read()` 成功后（第 102 行）、`destroy()` 成功后（第 139 行）
清零；`destroy()` 的 DEL 不受该标志阻断。真正的 `write failed`（`setex()` 抛异常，
第 122-125 行）仍记 `[ThinkSessionRedis] write failed` 日志并返回 false，该次写入丢失。Redis Cluster 不支持 SELECT（仅 db0），且本驱动 `ensureHandle()`
无条件 `select(db)`（`Redis.class.php:194`），不可直接用于集群部署；代理形态须先实测 `select` 可用。另注意本驱动**无锁**：
不仿照 files 驱动的 flock 加锁，同一 session id 并发请求各自读同一快照，后 `write()` 者以
整份数据覆盖前者，并发写场景须由业务层评估。

### 启用前检查要点（简表）

| 检查项 | 要点 |
| --- | --- |
| 启用顺序 | 驱动本体在 think-core（安装路径 `vendor/tiderjian/think-core/src/Library/Think/Session/Driver/Redis.class.php`，仓库内路径 `src/Library/Think/Session/Driver/Redis.class.php`），已合并入 think-core master（PR: https://github.com/quansitech/think-core/pull/362），将随新版本发布后经 qs_cmf 依赖升级启用；须先完成驱动发版与依赖升级，再按本文配置启用，本文档的合并不应早于驱动发版 |
| Redis 可用性/HA | Redis 单点故障即全站会话失败；高可用形态限主从/哨兵（需稳定主节点地址或前置代理；驱动只 `connect(host, port, timeout)`，无哨兵发现能力），或明确接受风险，并预演不可用时 session_start 失败的现象 |
| 告警 | PHP error_log 中 `ThinkSessionRedis` 关键字已接入告警，能区分连不上/select 失败/ext 缺失；运行期 `read failed`/`write failed`/`write skipped after read failure` 分别单独告警 |
| db 与前缀规划 | 会话用隔离 db（如缓存、队列之外另选会话 db）与明确前缀（默认 `sess:`，或按项目约定自选），避免与缓存、队列、测试键混杂误删 |
| 环境依赖 | 各节点已加载 ext-redis（配置 ACL 用户名时需 phpredis ≥ 5.3.0）且能解析/连通配置的 Redis host（容器内用服务名），`timeout` 按实测设置 |
| 容量 | 在线会话数决定键数量、单键为整份 session，TTL 越长存量越高，按创建速率×TTL 估容量并留余量 |
| 回退路径 | 删除/注释 config.php 中 `SESSION_OPTIONS`/`SESSION_TYPE` 与 `SESSION_REDIS` 即回原生 files；须知回退后 Redis 存量会话不可见，用户重新登录 |
