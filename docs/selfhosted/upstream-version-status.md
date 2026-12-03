# NetBird 上游版本状态

> 最近核对时间：2026-12-03。发布时间按上游 UTC 日期记录。

## 当前稳定基线

| 组件 | 稳定版本 | 发布时间 | 核对依据 |
| --- | --- | --- | --- |
| NetBird Server / Client | `v0.84.1` | 2026-12-01 | GitHub `releases/latest`，`prerelease=false` |
| NetBird Dashboard | `v2.100.0` | 2026-11-27 | Dashboard GitHub `releases/latest`，`prerelease=false` |

- [NetBird v0.84.1 release](https://github.com/netbirdio/netbird/releases/tag/v0.84.1)（当前稳定版本，已完成存量生产升级验收）
- [跨版本变更（v0.78.2...v0.84.1）](https://github.com/netbirdio/netbird/compare/v0.78.2...v0.84.1)
- [Dashboard v2.100.0 release](https://github.com/netbirdio/dashboard/releases/tag/v2.100.0)
- NetBird `v0.84.1` peeled commit：`c3cbccca7ec0cf3bfc0326f45d33a7684e70a07f`
- 核对时 `main` HEAD：`e6aa5a9d110b3a3750a3d2eb20ca1730fd1df72f`，仅为观察值，不作为部署目标。
- 首次安装继续用官方 `releases/latest/download/getting-started.sh`，生成后固定镜像。
- 存量外部 IdP 不强行迁移到组合容器，按现有拓扑分阶段升级。

## 本轮制品核对

官方 Release API 的 `getting-started.sh` digest 与实际下载 SHA256 一致：

```text
f14326e564ac2a6672ecd4f0b4b9cadb8c086160eed6f7b247ab44f9dac109a4
```

Windows amd64 MSI 的官方 asset digest 为：

```text
907ffe976c2be350b814de1df9f5aea5039d97aeaed1ce3a7c6e2786c2cce7e8
```

Linux `netbird_0.84.1_linux_amd64.rpm` 官方 asset 与实测下载 SHA256 为：

```text
4cd9012ef537196a99d60af1a749a4b8b33f84ab487b159cd1dfb9f458491bd2
```

本轮未在终端桌面批量执行 Windows MSI 安装；发放桌面客户端时仍需对实际下载文件做 SHA256 与 Authenticode 签名校验。不要把不含 MSI 条目的 `checksums.txt` 当作已校验安装包。

已在实际 Linux amd64 宿主机通过 `skopeo` 经受控代理按多架构 OCI index 拉取并核对官方平台 `Image ID`：

| 镜像 | 官方多架构 OCI Index Digest | 实测 `linux/amd64` Image ID |
| --- | --- | --- |
| `netbirdio/management:0.84.1` | `sha256:608c638914440799bf811bed9642ded3ffbd1f4294b5d70c69e8ac8cf867ef2e` | `sha256:3a287db213b8dc82c3e030ede31d28ba19dbb7dc0fdd481df5e25a746b619842` |
| `netbirdio/signal:0.84.1` | `sha256:01cd37b0c8a923d4b295a9ee57c540c46b815a67b064c37eaa2689c31b0ae5aa` | `sha256:1c508ff0c0acd9947840abe454744de962edafc09af607ea136328d8bbb50cdf` |
| `netbirdio/relay:0.84.1` | `sha256:8fe0bec169a2889b80124b5835733b70bb33efd0da1166f50b55fbc233cfb158` | `sha256:bf629df0c2fa72d440917119251ccf5902edebd4c333ed71005c044203ef7a2d` |
| `netbirdio/netbird:0.84.1` | `sha256:930fdb6e8ed56612538c88cb3c2079d7bd9b17f944c4754fb0a8f2a86f01e867` | `sha256:99d32e37e50a1f5a96db298e4890c683ea9c83fb70c499e7f7a1af0ea68725af` |
| `netbirdio/netbird:0.84.1-rootless` | `sha256:73990b1870247ffe4c73e81d6a495cd3734aa404ac50ea03a932bb6691eb353d3` | `sha256:3f10485a369f27cd784307463cd38756eca29922a8f1253b34285cda9db93c28` |
| `netbirdio/dashboard:v2.100.0` | `sha256:0b06599c1ce9b91448faf3fae682fe66603c67034b2bd093dc66165283d031cd` | `sha256:8f143e3936fd78f3561298c1c610b00cadc1346903f38c7b517a06216f5ec9c8` |

另通过官方 OCI Registry 核对组合容器与 Proxy 的 `0.84.1` manifest index，均包含 `linux/amd64` 与 `linux/arm64`（这仅是制品可用性检查，不是现场部署验收）：

| 镜像 | 官方 Multi-arch Manifest Index | 现场状态 |
| --- | --- | --- |
| `netbirdio/netbird-server:0.84.1` | `sha256:ed0d0ffd29412c74e70b99c8db7f7d739181c9e482a1d4b2a5905a37d67c24e4` | 待组合容器实测 |
| `netbirdio/reverse-proxy:0.84.1` | `sha256:7479216e4e2be04c8b8f03689d72bf913e1e24e5f2416cf89e52dc406fcbafc4` | 待 Proxy 场景实测 |

无直接公网出向的节点通过同 VPC 带外跳板交付已校验压缩包并 `docker load`，校验压缩包 SHA256 与导入后的 `Image ID` 一致。固定官方标签与 `IfNotPresent` 允许现有节点复用本地镜像，新增或重建节点仍需预置镜像或同步内网仓库。

## 本轮真实部署与验收

- **外部 IdP 存量控制面升级**：保留原多容器外部 IdP 架构（`Caddy 2.11.4`、`Coturn 4.18.0-r0`、外部 IdP 与 `PostgreSQL 16` 保持不变），仅将 `Management`、`Signal`、`Relay` 升级到 `0.84.1`，`Dashboard` 升级到 `v2.100.0`。升级前完成配置、在线 SQLite 备份（`store.db` / `events.db` / `access_logs.db` 均通过 `PRAGMA integrity_check`）、对象数量基线以及 PostgreSQL `pg_dumpall`。升级后 `Management` 自动完成 `peers.meta_system_hardware_uuid` 表结构迁移，所有核心表及对象数量一致。
- **Relay QUIC、WS 与证书检查**：独立 Relay 同时保持 `:33080` 上 TLS/WS 与 QUIC/UDP 监听，客户端核验 `Available via quic`，WS `/relay` 握手返回 `101`，宿主机证书巡检服务返回指纹匹配且不误重启。
- **控制面宿主机巡检与收敛**：识别并处理多项宿主机隐性运行问题：使用 `/etc/tmpfiles.d/20-systemd-osc-context.conf -> /dev/null` 官方屏蔽触发 SSH 登录 `08;start=...` OSC 3008 乱码的 `/etc/profile.d/80-systemd-osc-context.sh`；在单文件挂载原路径下原地移除反向代理 `Caddyfile` 全局 `debug`（保持同一 inode 并校验热重载）；修正系统代理环回地址偏差并补充 NetBird 网段 `100.64.0.0/10` 与控制面域名到 `NO_PROXY`；清理 `/etc/security/limits.conf` 中与上层冲突的 `soft > hard` 条目并验证交互登录 `ulimit`；仅升级不重启 `dockerd` 的系统安全更新（跳过需重启守护进程的 Docker 引擎小版本），清理多版本历史无用镜像。
- **7 个基础设施 Peer 分阶段验收**：依次完成 1 台 Rootless 备用节点 Canary（保留 `NB_CONFIG` 与原 entrypoint）、控制面同机 Routing Peer（Kernel 模式）、另一公有云独立 bridge VPC Routing Peer（Userspace 模式，业务容器 DNS/TCP 与 `RestartCount`/`StartedAt` 未变化）、Kubernetes 双节点 DaemonSet（先改 `OnDelete` 逐节点试点再恢复 `RollingUpdate maxUnavailable=1`，核对 Pod IP、ClusterIP、NodePort、Pod 外联及指标采集计数持续增长且零业务 Pod 重启）、单副本 Kubernetes 定向公网出口 Deployment（精确目标路由、无 `0.0.0.0/0`），以及 1 台 Linux RPM 跳板机升级。
- **Console 页面复核**：Dashboard 页面重新加载后确认版本显示 `Management v0.84.1`、`Dashboard v2.100.0`，原有更新提示横幅消失。

组合 `netbird-server` 新装、Reverse Proxy、嵌入式 VNC Server 以及 Windows/MSI 客户端批量部署没有在本轮执行。不要把上述存量升级路径的实测边界扩展成所有场景均已验证。

详细步骤见 [QUIC 手册](../operations/relay-quic-runbook.md)、[Legacy 外部 IdP 升级手册](../operations/legacy-external-idp-upgrade.md)、[容器化 Routing Peer 手册](../operations/containerized-routing-peer-runbook.md) 与 [Kubernetes 路由手册](../operations/kubernetes-routing-peer-runbook.md)。

## 跨版本注意点（`v0.79.0` 至 `v0.84.1`）

升级前请按需核对上游逐版 release notes，重点关注以下行为变化：

- **`v0.79.0` Legacy Caddy 端口契约**：多容器拆分架构中，Management gRPC 兼容监听迁移到 `33073`，Caddy 需拆分 `/api/* -> management:80` 与 `/management.ManagementService/* -> h2c://management:33073`。
- **`v0.81.0` MySQL 存储弃用与隧道边界**：弃用 MySQL Management 存储（提供 `netbird-mysql-migrate` 迁移到 SQLite/Postgres）；用回环端点寻址替代 eBPF WireGuard 代理，降低内核兼容门槛。
- **`v0.82.0` HA 切换与访问日志拆分**：高可用 Routing Peer 增加延迟滞回切换阈值与 `NB_HA_RELAYED_SWITCH_DELAY`（默认 `30s`）；将访问日志独立至 `access_logs` 存储（可通过 `NB_ACCESS_LOG_STORE_ENGINE` 等变量配置）。
- **`v0.83.0` 守护进程安全与安装器增强**：强化守护进程配置文件归属校验并拒绝明文 `tcp://` `--daemon-addr`；新增 `NB_AUTH_SECRET`、`NB_STORE_ENCRYPTION_KEY`；`getting-started.sh` 新增 CrowdSec AppSec（`NETBIRD_ENABLE_CROWDSEC_APPSEC`）与 `NETBIRD_AGENT_NETWORK`。
- **`v0.84.0` CLI 契约收紧与行为变化（重点）**：
  - 子命令标志收紧：`--setup-key` / `--setup-key-file` / `--preshared-key` / `--hostname` / `-m` 仅可用于 `up` / `login`；`--anonymize-level` 仅可用于 `status` / `debug`；`--config` 仅可用于 `run` / `install` / `reconfigure`（容器或 `service run` 可继续读取 `NB_CONFIG`）；移除 `--admin-url`；SSH `--login` 弃用并替换为 `--user` / `-u`；`NB_*` 环境变量集中优先于 CLI 参数；Rosenpass 已弃用。
  - 状态文件自动重写：`v0.83 -> v0.84` 首次启动会重写 `default.json` 等状态文件结构（新增 `AuthKey`、`ServerVNCAllowed`、`DisableVNCApproval`、`Owners`，移除 `AdminURL`），整文件 SHA256 会变化，但核心 `PrivateKey` 与 `SSHKey` 保持不变，升级验收需同时核对 `PrivateKey` 哈希与公钥身份。
  - Linux ACL `DROP` 规则现于 `prerouting`（DNAT 前）执行；桌面网络切换不再直接重启整套引擎，改为热重连（可用 `NB_DISABLE_NETWORK_CHANGE_REDIAL=true` 回退）；新增 opt-in Peer Auth 与默认关闭的 Embedded VNC Server（需 Dashboard `v2.100.0+` 与 `--allow-server-vnc`）。
- **`v0.84.1` 补丁修复**：修复反向代理访问策略 ID 与网络映射回退逻辑。
- **既有约束继续适用**：One-off Key 的 `usage_limit > 1` 仍返回 HTTP `422`；Policy API 的 `ports` 与 `port_ranges` 互斥；官方脚本保留占位域名 `netbird.example.com` 会被拒绝，新装脚本不可替代存量升级。

## 当前标签示例

新装按官方生成结果确认组合服务端及 Proxy；下面只是固定标签示例：

```yaml
services:
  dashboard:
    image: netbirdio/dashboard:v2.100.0
  netbird-server:
    image: netbirdio/netbird-server:0.84.1
  routing-peer:
    image: netbirdio/netbird:0.84.1
```

目标平台的 manifest、配置与兼容性检查方法见 [上游维护流程](../maintenance/upstream-upgrade-workflow.md)。

## 后续核对

```bash
curl -fsSL https://api.github.com/repos/netbirdio/netbird/releases/latest \
  | jq -r '.tag_name, .published_at, .html_url, .prerelease'
curl -fsSL https://api.github.com/repos/netbirdio/dashboard/releases/latest \
  | jq -r '.tag_name, .published_at, .html_url, .prerelease'
git ls-remote https://github.com/netbirdio/netbird.git HEAD refs/heads/main
```

只有各仓库 `releases/latest` 且 `prerelease=false` 才是稳定基线。Git 远端查询失败时可用官方 GitHub Git refs API 核对，并记录替代路径；不能拿旧缓存当作新证据。

历史版本和已经完成的旧实测保留在 [CHANGELOG](../../CHANGELOG.md) 与 [存量外部 IdP 升级手册](../operations/legacy-external-idp-upgrade.md)，不机械替换历史版本号。
