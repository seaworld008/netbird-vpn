# Legacy 外部 IdP 部署升级与回滚

> 适用场景：早期 NetBird Docker Compose 使用独立 Management、Signal、Relay、Dashboard，并连接外部 IdP 和数据库。目标是在不改变现有账号、密码、Peer 身份和策略的前提下升级 NetBird 核心组件。
>
> 文中的 `0.77.0` 清单是一次已完成实测的历史证据，不代表当前稳定版。执行新
> 升级前先查看[上游版本状态](../selfhosted/upstream-version-status.md)，并在目标
> 版本上重新完成备份、分阶段切换与回归；不要机械替换历史证据中的版本号。

## 1. 先识别部署模型

不要看到官方新架构就直接运行迁移脚本。先保存真实拓扑：

```bash
docker compose config > pre-upgrade-compose.rendered.yml
docker compose config --images | sort > pre-upgrade-images.txt
docker compose ps
docker inspect $(docker compose ps -q) > pre-upgrade-containers.json
```

重点确认：

- 身份源是嵌入式还是独立服务。
- 用户数据在 SQLite、PostgreSQL 或其他数据库。
- Management 数据卷和数据库卷的实际名称。
- 反向代理、Coturn、IdP、数据库是否由同一 Compose 管理。
- 官方 combined-container 迁移工具是否明确支持当前身份架构。

若工具不支持外部 IdP 拓扑，优先保留现有架构并原地升级 NetBird 核心组件。强行迁移可能让账号映射、OIDC 配置和用户数据脱节。

## 2. 升级边界

一次变更只处理必要组件：

| 组件 | 本轮动作 | 原因 |
| --- | --- | --- |
| Management / Signal / Relay | 升级到同一稳定版本 | NetBird 核心协议和管理面保持一致 |
| Dashboard | 升级到匹配的稳定版本 | 管理界面与 API 能力匹配 |
| 外部 IdP | 默认保持原版本 | 避免账号、OIDC 和数据库同时迁移 |
| PostgreSQL | 默认保持原版本 | 降低数据变更范围 |
| Caddy / Coturn | 无明确修复需求则保持 | 避免网络入口与核心升级耦合 |

生产 Compose 所有镜像都应有明确标签。保留旧版本也是明确决策，不是遗漏。

## 3. 完整备份

### 3.1 配置和卷清单

```bash
BACKUP_DIR="backup/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP_DIR"
cp docker-compose.yml "$BACKUP_DIR"/
cp .env management.json dashboard.env Caddyfile "$BACKUP_DIR"/ 2>/dev/null || true
docker compose config > "$BACKUP_DIR/docker-compose.rendered.yml"
docker compose config --images > "$BACKUP_DIR/images.txt"
docker volume ls > "$BACKUP_DIR/volumes.txt"
```

不要把包含密码或令牌的备份提交到 Git。备份目录权限建议设为 `0700`。

### 3.2 数据库备份

外部 PostgreSQL 示例：

```bash
docker compose exec -T postgres pg_dumpall -U postgres \
  > "$BACKUP_DIR/postgres-all.sql"
test -s "$BACKUP_DIR/postgres-all.sql"
```

SQLite 示例，文件名以现有部署为准：

```bash
sqlite3 /path/to/store.db 'PRAGMA integrity_check;'
sqlite3 /path/to/events.db 'PRAGMA integrity_check;'
```

两条命令都应返回 `ok`。只复制一个正在写入但未校验的数据库文件，不算可恢复备份。

### 3.3 校验清单

```bash
find "$BACKUP_DIR" -type f -print0 | sort -z | xargs -0 sha256sum \
  > "$BACKUP_DIR/SHA256SUMS"
(cd "$BACKUP_DIR" && sha256sum -c SHA256SUMS)
```

在维护窗口开始前确认备份位于服务器之外的第二存储位置，并记录恢复负责人。

## 4. 生成升级后的 Compose

只修改镜像标签，不改账号、密码、OIDC issuer、client ID、卷名和域名：

```yaml
services:
  dashboard:
    image: netbirdio/dashboard:v2.91.1
  signal:
    image: netbirdio/signal:0.77.0
  relay:
    image: netbirdio/relay:0.77.0
  management:
    image: netbirdio/management:0.77.0
```

先做静态检查：

```bash
: "${BACKUP_DIR:?set the verified pre-upgrade backup directory}"
docker compose config >/tmp/netbird-upgrade.rendered.yml
docker compose config --images
git diff --no-index "$BACKUP_DIR/docker-compose.yml" docker-compose.yml || true
```

检查差异时，预期只有计划内的镜像标签和必要兼容字段变化。

## 5. 分阶段发布

```bash
docker compose pull dashboard signal relay management
docker compose up -d --no-deps signal relay management
docker compose ps
docker compose logs --since=10m --tail=300 signal relay management
docker compose up -d --no-deps dashboard
```

服务名要按现有 Compose 调整。不要在包含其他业务容器的目录执行 `down -v`，也不要使用会误删其他 Compose 项目容器的 `--remove-orphans`。

切换前先从独立客户端连续探测 Dashboard、未授权 API 和 OIDC discovery。不要只在
服务器本机探测，否则反向代理、DNS 或公网入口故障可能被漏掉：

```bash
while true; do
  date -Ins
  curl -sk -o /dev/null -w 'dashboard=%{http_code}\n' \
    https://netbird.example.com/
  curl -sk -o /dev/null -w 'api=%{http_code}\n' \
    https://netbird.example.com/api/users
  curl -sk -o /dev/null -w 'oidc=%{http_code}\n' \
    https://netbird.example.com/.well-known/openid-configuration
  sleep 1
done
```

若服务器保留了已经失效的本地代理环境变量，`curl` 会把代理失败误报成 NetBird
服务失败。先记录代理配置，再用不经过代理的命令复核；不要为了排障直接删除全局
代理配置：

```bash
env -u HTTP_PROXY -u HTTPS_PROXY -u ALL_PROXY \
    -u http_proxy -u https_proxy -u all_proxy \
  curl --noproxy '*' -skI https://netbird.example.com/
```

## 6. 验收矩阵

| 层级 | 验证 | 通过标准 |
| --- | --- | --- |
| 容器 | `docker compose ps` | 目标组件运行且无重启循环 |
| 管理面 | 登录 Dashboard | 原账号、组、策略、网络资源完整 |
| Peer | `netbird status` | 原 Peer 身份、IP 和连接正常 |
| 路由 | 访问授权内网 HTTPS/TCP | 真实业务协议成功 |
| 拒绝 | 非授权 Peer 访问同一目标 | 请求失败 |
| 数据面 | 对比 Routing Peer 传输计数 | 请求后计数增长 |
| 身份 | 新开无痕登录流程 | OIDC/MFA 正常，不依赖旧会话 |

不要只用 `ping` 判定失败。云主机或目标服务可能禁用 ICMP，但 TCP 端口仍然正常。

## 7. 已验证的最小中断执行模式

以下是一次从上一稳定版本升级到 NetBird `0.77.0` / Dashboard `v2.91.1` 的脱敏
实测结果，用于说明验证方法，不是所有环境都能达到的中断 SLA：

- 先拉取并记录四个目标镜像摘要，再进入切换窗口。
- 配置、Management 数据、两个 SQLite 数据库和外部 PostgreSQL 均做备份；
  SQLite `integrity_check`、PostgreSQL dump 结束标记和 SHA256 全部通过。
- 为获得一致的数据卷副本，Management 短暂停止约 1 秒；外围 IdP、数据库、
  Caddy 和 Coturn 不重建。
- 只重建 Management、Signal、Relay、Dashboard，Compose 操作约 5 秒；独立探针
  观测到约 4.8 秒 `502`，随后恢复为 Dashboard `200`、未授权 API `401`、OIDC
  discovery `200`。
- 数据库完整性、表数量、迁移日志、容器重启次数和原有 Peer 连接均通过复核。

Routing Peer 随后逐个升级。这里有一个容易误判的时序：
`netbird status --check ready` 成功只说明守护进程和控制连接已经就绪，不保证
Network Resources、Peer 列表、路由和转发路径已经收敛。实测中独立 Routing Peer
曾短暂出现 `Networks: -`，随后才恢复原资源和路由。每个 Peer 都必须继续等待并
核对：

```bash
docker exec netbird-routing-peer netbird status
docker exec netbird-routing-peer netbird status -d
ip route show
nc -vz 192.0.2.10 443
```

通过标准是原 NetBird IP、FQDN、Network Resources 和身份文件保持不变，真实 TCP
成功，且请求前后传输计数增长。只有这些条件都满足，才能继续升级下一个 Peer。

## 8. 回滚

触发条件包括持续重启、登录失败、策略丢失、既有 Peer 大面积离线或关键资源不可达。

1. 停止继续升级其他组件。
2. 恢复升级前 Compose 和配置。
3. 用原固定标签重新创建核心容器。
4. 若出现数据格式或身份数据异常，再按已验证备份恢复数据库/卷。
5. 重复完整验收矩阵。

```bash
: "${BACKUP_DIR:?set the verified pre-upgrade backup directory}"
cp "$BACKUP_DIR/docker-compose.yml" .
docker compose config
docker compose up -d
docker compose ps
```

不要默认回滚数据库。先确认升级是否真的写入了不兼容数据格式，避免用旧备份覆盖维护窗口后的有效变更。

## 9. 升级记录模板

### 9.1 NetBird 0.79.0 的 Caddy legacy gRPC 兼容项

在独立 Management、Signal、Relay、Dashboard 和外部 IdP 的旧拓扑中，
NetBird 0.79.0 将 legacy Management gRPC 兼容监听放在容器端口 `33073`。
Caddy 必须保留按路径拆分的 HTTP/2 明文代理：

```caddyfile
reverse_proxy /api/* management:80
reverse_proxy /management.ManagementService/* h2c://management:33073
```

实际配置可能还包含 OIDC、Dashboard 和 Relay 路由；只调整对应的 Management
gRPC 上游，不要覆盖整份 Caddyfile。变更后执行 `caddy validate`，并确认 Caddy
容器已加载挂载文件，然后检查 Management、Signal、Relay 与 Routing Peer 的
`Connected` 状态。若出现 `unknown service management.ManagementService`，先
检查该端口与转发路径，不要删除 Peer 身份或重新生成 Setup Key。

### 9.2 NetBird 0.84.1 / Dashboard v2.100.0 存量升级要点（2026-12-03）

在保留外部 IdP、PostgreSQL 16、Coturn 与 Caddy 的同一存量架构上，从 `v0.83.1` / `v2.98.0` 升级至 `v0.84.1` / `v2.100.0` 时验证了以下关键要点：

1. **受控离线镜像同步**：控制面及内网集群节点无直接公网出向时，经由同 VPC 带外跳板搭配 `skopeo` 经受控宿主代理按官方多架构 OCI index 拉取并核对 `linux/amd64` 平台 `Image ID`，校验 `.tar` 归档 SHA256 后离线 `docker load`，全过程不修改或重启生产 `dockerd`。
2. **数据库与配置备份**：升级前完成在线 SQLite 一致性备份（`PRAGMA integrity_check=ok`）与对象基线统计、PostgreSQL `pg_dumpall` 与身份目录备份；`Management 0.84.1` 启动时自动完成 `peers.meta_system_hardware_uuid` 字段迁移且核心对象数不变。
3. **Caddy 单文件挂载原地生效**：清理反向代理 `Caddyfile` 遗留全局 `debug` 等参数时，必须在宿主机挂载原路径原地覆盖写入以保留容器内部同一 `inode`，再执行 `caddy validate` 与零停机 `caddy reload`，不可用 `mv` 替换造成容器继续持有旧 `inode`。
4. **7 个基础设施 Peer 分阶段校验**：按“Rootless Canary（保持 `NB_CONFIG` 与原 entrypoint）-> 控制面 Routing Peer -> 其他云 VPC Routing Peer -> Kubernetes DaemonSet（`OnDelete` 逐节点结合监控与业务联合回归后恢复 `RollingUpdate maxUnavailable=1`）-> 单副本定向出口 Deployment -> Linux RPM 跳板客户端”的顺序分批切换。注意 `v0.83 -> v0.84` 首次启动会重写 `default.json` 结构，应以 `PrivateKey` 哈希、NetBird IP、FQDN 与节点公钥验证身份连续性。

历史 `0.77.0` 实测段落与下方记录模板保留作为参考，不把历史基线机械替换为新版本测试。

```text
变更时间：
升级前 NetBird / Dashboard：
升级后 NetBird / Dashboard：
保留版本的外围组件：
备份路径与 SHA256 校验：
升级组件：
授权链路结果：
非授权链路结果：
异常与处置：
回滚点：
执行人 / 复核人：
```

官方参考：

- https://docs.netbird.io/selfhosted/maintenance/upgrade
- https://docs.netbird.io/selfhosted/maintenance/backup
- https://docs.netbird.io/selfhosted/migration/combined-container
