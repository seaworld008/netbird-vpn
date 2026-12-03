# 脱敏实战经验

这些经验来自本仓库相关的真实配置、升级和排障会话，已经移除客户名称、真实地址、凭据和敏感拓扑。它们补充文档中的通用步骤，不把某次现场值当成固定模板。

## 1. 团队访问收敛

当用户要求旧新配置不能并存时，正确顺序是：

1. 盘点旧组、旧 Policy、旧 Key、现有 Peer 和所有依赖。
2. 创建目标团队组，先迁移现有 Peer。
3. 按数据库、域名、VPC 等职责创建独立最小 Policy。
4. 创建有资产含义的 One-off Key，不保存明文。
5. 验证目标组的 Peer、Policy、Key 精确数量。
6. 经授权删除旧 Policy、旧 Key 和旧组，再次确认旧行消失且目标行仍存在。

Dashboard 的成功提示不能证明收敛完成。必须重新加载列表和详情，用精确名称与数量验证。

## 2. 浏览器自动化

Dashboard 导航和角色选择器在页面尚未完成加载时可能超时。不要持续重试旧 selector；获取新页面状态，使用当前可见导航元素继续。`/routes` 等凭记忆构造的地址可能不是当前实际入口，应以页面和官方文档为准。

## 3. 定向公网出口

看到某个 Peer 在线、属于候选组且自身能访问公网，只能说明它可能成为 Routing Peer，不能证明：

- Network / Route 已正确绑定。
- 目标只对指定来源组分发。
- Pod / 容器有正确的公网 SNAT。
- 目标实际看到获准公网 IP。

上线必须验证客户端路由、Routing Peer 计数和目标侧来源 IP。若尚未完成这些证据，只能报告“发现候选路径”，不能报告“定向出口已完成”。

## 4. Standalone Routing Peer

`NB_USE_NETSTACK_MODE=true` 改变隧道数据面，但容器使用 host 网络时仍与宿主机共享网络命名空间。在多用途 Docker 主机上，已验证的安全默认是独立 bridge + Userspace，并从业务容器内部对比 DNS、SNAT、TCP 和重启次数。

公网 IP 能访问不代表 VPN 私网数据面可用。客户端 LAN `/24` 与远端 VPC `/16` 重叠时，最长前缀会把流量留在本地；用 `/32` 或非重叠目标并检查实际路由、传输计数或抓包。

## 5. Kubernetes Routing Peer

回滚审计需要同时看 Dashboard、Routing Peer 主机、Kubernetes 节点和真实 TCP。临时 Route / NAT 是否清除，要在每个相关层确认；一个备用 Peer 离线表示冗余下降，不等于主路径已经故障。

UDP 请求发往网段网络地址等无效目标可能产生错误，不应直接归因于 K8S 路由。沿实际源、目标、协议和错误归属定位。

## 6. 控制面升级

外部 IdP 的 Legacy 多容器架构不能因为官方出现 combined 模式就强制迁移。先确认迁移工具是否支持当前 IdP 和数据库；不支持时保留架构，只升级获准核心组件，并验证备份完整性、数据库、OIDC、原 Peer 身份、策略和真实业务。

`status --check ready` 可能早于 Networks 和路由收敛。Routing Peer 升级后要继续等待完整状态、原身份、Resource、路由、真实 TCP 和计数恢复，再升级下一个。

## 7. Setup Key

Setup Key 注册机器，不是共享人员账号。长期办公设备优先每机 One-off；Reusable 只用于短期批量注册，usage limit 等于计划设备数，完成后立即撤销。Key 过期或撤销不影响已注册 Peer，因此不需要为了“长期使用”保留无限期 Key。

One-off 的语义就是单次使用，不能把它和大于 `1` 的 usage limit 组合。NetBird v0.77.1 起，这类 Public API 请求会返回 HTTP `422`，不再静默把上限改成 `1`；批量注册应显式改为 Reusable，并在完成后撤销。

已使用的 One-off Key 不能恢复明文或改名。命名和资产备注要在创建前设计好；任何长期记录只保留 Key 名称、状态和关联对象，不保留值。

## 8. Policy API 端口表达

同一条 Policy 规则不能同时提交 `ports` 和 `port_ranges`，创建和更新都会以 HTTP `422` 拒绝。自动化需要把单端口和区间混在一条规则时，统一写成 `port_ranges`：单端口使用相同的 `start`、`end`，不要根据 Dashboard 的视觉输入推断 API 可以混用两个字段。

## 9. 不要把应用故障误判为网络故障

请求经过 NetBird 后出现 API 500、缓存错误或异步异常，不代表隧道故障。若 TCP 已成功到达应用，应继续关联拥有该错误的服务日志和数据库错误。例如字段缺失属于 schema / migration 问题，重部署应用或修改 VPN 都不会修复。

## 10. 间歇超时与中继传输

- 同一开发机多个服务响应变慢时，先用路由节点直连、同一时段应用探测及隧道/
  出口包头对照。读取真正拥有socket的容器网络命名空间，宿主机累计重传不能替代。
- 旧内核的tcp_tw_recycle与NAT时间戳可导致SYN到达容器但没有SYN-ACK；用
  PAWSPassive/ListenDrops增量支持单项修正，不批量统一其他TCP参数。
- TCP端口范围不会放行UDP；公网Routing Peer的实际WireGuard端口常见51820。
  新规则后应重新验证ICE/P2P，不能只看到安全组保存成功就宣布恢复。
- 独立Relay缺TLS时可能只有WS监听；Caddy HTTP/3占用UDP443不等于QUIC已启用。
  协调端口归属、受校验的TLS上游和证书续期，不跳过验证，不拆成两个无共享会话的Relay。
- 文件证书更新不一定自动重载；按有效证书与实际服务指纹决定是否只重启Relay。
- 不能将P2P应用探测写成QUIC中继压测；WS101也不等于完整认证/回退数据面。

## 11. 升级与离线镜像交付

先核心组件、后QUIC改造、再逐个Routing Peer，每阶段有独立回滚点。保留外部IdP，
先核验SQLite在线备份及对象数量。Kubernetes双节点先用OnDelete控制单节点替换，
确认身份、资源、Pod/Service/NodePort/外联和监控后再继续；最后恢复原更新策略并
保存可用声明清单。只清理或重建获准的路由实例，不因离线旧Peer存在就删除对象。

镜像仓库写入拒绝时，不扩大权限或换成latest；可交付已核验官方归档，比较SHA256
和导入image ID，并记录新节点需要预置镜像。Compose v1必要时只停、删、建对应
Routing Peer容器，保留独立身份和同机业务；不要通过重启Docker解决旧工具重建问题。

## 12. 迁移宽规则与验收堡垒机

- 所有新 Peer 自动进入 `All`。注册堡垒机或备选路由节点前，按组 ID 展开宽规则的来源、目标、方向、直接 Peer 和资源引用。策略列表里的名称可能隐藏组的真实用途，组详情也可能同时挂有启用与停用的资源。
- 需要保留旧权限时，在注册前保存旧 Peer 的 ID 集合和已启用资源，先创建等效的固定成员组和细分规则，复核成员和资源后逐条停用宽规则。每步探测旧业务并保留可恢复的原规则。若要重新启用包括 `All` 的旧规则，先隔离本次新增 Peer，防止它们继承旧权限。
- 堡垒机先发放一个 `/32` 和业务端口。宿主机与实际发起连接的应用容器分别探测，核对发往该目标的路由表和指定 Peer 的计数，再扩到获准目标。TCP 握手、堡垒机资产授权、浏览器登录和会话回放各保留独立证据。管理后台可见的资产仍需通过实际登录账号的工作台授权检查。
- 独立 bridge 的备用节点先从其网络命名空间探测每个目标，在宿主机出口核对 SYN、SYN-ACK 和真实 SNAT 源地址。进入生产 HA 后再验证指定节点的 overlay 转发。切换测试在获准窗口执行，记录会话重连和恢复主路径的结果。

## 13. 生产安全更新分批验证

- 分别核对 NetBird、Dashboard 的官方稳定发布、修复公告和当前部署的容器或包来源。盘点每个 Network、legacy Route 和 Exit Node 的唯一在用节点。区分未绑定候选、已验证备用、唯一生产路由、普通客户端及离线资产。
- 先核对实际的 Management 存储和外部 IdP，备份数据库、证书、配置与旧镜像摘要。对 SQLite 做一致性备份和完整性检查，确认数据库迁移前有可恢复的副本。验证反代实际来源后再配置可信范围。按现有架构分阶段更新 Management、Signal、Relay 和 Dashboard。回滚时根据存储迁移情况决定是否一起恢复数据库。参见 [自建升级](https://docs.netbird.io/selfhosted/maintenance/upgrade) 和 [备份与恢复](https://docs.netbird.io/selfhosted/maintenance/backup)。
- 从无生产路由的候选节点或独立测试环境开始。控制面与入口、每个路由节点和操作系统补丁分阶段验证。系统升级前预览包事务和服务重启影响，确认带外入口和启动回退。更新单路由、共享宿主机或 Kubernetes 节点前核对其业务影响。维护结束后逐台回读客户端版本、Peer 身份和路由，离线与缺少管理权限的终端继续列为待更新。
- 守护进程短时未就绪可在预设时限内重试。升级后即使 Peer 地址、Signal 和路由表均恢复，仍用代表性业务端口和传输计数确认数据面。记录直连与中继切换的时间；超过验收时限时恢复旧包、服务定义和升级前的身份配置，再复测业务。先用隔离试点查明差异，再推广至生产路由或批量更新终端。
- 操作系统补丁验收要核对实际启动内核。云镜像可能只装了具体版本的内核包，常规软件更新可能漏掉新 ABI。按发行版确认内核跟踪包，复核旧内核启动项、云盘快照状态和重启后的容器清单。
- 跨发行版升级先核对锁定包来源和升级器的计划移除项。对云厂商维护的初始化组件，保留厂商版本约束并核对该发行版的官方更新包。升级后复核软件源对应的新发行版，恢复适用的 Docker 软件源和包构建，再检查原数据盘、SSH、容器及业务链路。参见 [Ubuntu Server 跨版本升级](https://ubuntu.com/server/docs/how-to/software/upgrade-your-release/) 和 [阿里云 cloud-init 维护说明](https://help.aliyun.com/zh/ecs/user-guide/install-cloud-init)。
- 路由 Pod 和 Kubernetes 宿主机分别核对版本。先预检节点排空与工作负载迁移。若本地数据或业务 Pod 阻塞排空，记录实际对象并把宿主机维护留待满足迁移条件时处理。
- 逐台回读客户端上报的版本并记录在线与离线状态。指定更新目标只表示发布了更新策略。需要强制更新时核对客户端支持范围，并安排可接受客户端重启的窗口。窗口结束时复核强制开关和待更新设备。参见 [客户端自动更新](https://docs.netbird.io/manage/peers/auto-update)。
- 大镜像或系统包下载受阻时，可在可访问官方源的机器按原始镜像摘要或已验签的软件仓库 SHA256 下载，再通过已核对指纹的 SSH 上传。导入镜像后复核运行平台和 image ID，并用包管理器再次预检完整事务。

## 14. 多云分阶段升级、跨版本身份与宿主机环境审计

- **Rootless 备选 Canary 与多云分阶段顺序**：存在非唯一关键的 `rootless` 容器 Peer 时，可先以该节点作为升级 Canary（同时保留原 `entrypoint` 如 `/usr/local/bin/netbird service run` 与 `NB_CONFIG` 环境变量），再升级控制面、控制面单节点 Routing Peer、其他云 VPC Routing Peer、Kubernetes 节点（先设为 `OnDelete` 逐台替换并完成业务/监控联合回归，再恢复 `RollingUpdate maxUnavailable=1`）、单副本定向出口 Deployment，最后升级跳板与办公客户端。
- **`v0.83 -> v0.84` CLI 收紧与状态文件重写**：`v0.84.0+` 将 `--config` 收紧到 `run` / `install` / `reconfigure`，容器与服务入口应依赖 `NB_CONFIG`；首次启动还会自动重写 `default.json` 等状态文件字段（新增 `AuthKey`、`ServerVNCAllowed` 等并移除 `AdminURL`），整文件 SHA256 会正常变更，但 `PrivateKey` 与 `SSHKey` 保持不变。升级前后应额外提取并比对 `PrivateKey` 哈希与节点公钥。
- **同 VPC 带外跳板与 `skopeo` 精确摘要分发**：控制面无直接公网出向且禁止轻易重启 `dockerd` 时，可在带外跳板经受控宿主代理用 `skopeo copy` 按官方 multi-arch OCI index 校验并拉取指定平台镜像导出 `.tar`，核对归档 SHA256 与各节点 `docker load` 后的 `Image ID` 后再分批重启容器；离线/内网集群务必预先导入同 tag 镜像（包含 `IfNotPresent` 的 Kubernetes 节点），并清理历史多个大版本残留的旧镜像与 `/tmp` 归档。
- **控制面宿主机运行环境隐性问题治理**：
  1. 新发行版（如 Ubuntu 26.04 / `systemd 259`）默认的 `/etc/profile.d/80-systemd-osc-context.sh` 会在非支持的终端中输出 `08;start=...;type=shell;...` OSC 3008 乱码；仅删链接会被 `systemd-tmpfiles` 恢复，需在 `/etc/tmpfiles.d/20-systemd-osc-context.conf` 指向 `/dev/null` 完成官方屏蔽并复测交互 PTY 登录。
  2. 反向代理单文件 bind mount（如 `Caddyfile`）不得长期保留全局 `debug`；修改时应原地覆盖写以保持容器挂载的同一 inode，随后执行配置校验与热重载。
  3. 检查 `/etc/environment` 与 `/etc/profile` 的系统代理设置，避免把本机代理写成失效地址，或缺少 `100.64.0.0/10` 与自建控制面域名的 `NO_PROXY` 例外导致探测绕行。
  4. 清理 `/etc/security/limits.conf` 中与上层配额冲突的 `soft > hard` 条目，并在真实 PTY 登录验证 `ulimit -Sn/-Hn`。
  5. 安全补丁升级仅执行与容器运行时解耦的系统安全包，刻意跳过会触发 `dockerd` 重启的 `docker-ce` 引擎小版本升级，避免影响同机生产容器。
