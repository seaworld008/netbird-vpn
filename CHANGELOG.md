# CHANGELOG

## Unreleased

- 在 `README.md`、`部署说明.md` 与 `docs/selfhosted/quickstart-modern.md` 明确自建部署的域名、中国大陆 ICP 备案、裸 IP/明文 HTTP 限制、非大陆无域名替代方案及控制面公网 IP 边界（仅文档级校验）

## 0.8.0 - 2026-12-03

- 将官方稳定基线升级至 NetBird `v0.84.1`、Dashboard `v2.100.0`，记录官方 multi-arch OCI index、`getting-started.sh`、Windows MSI 与 Linux RPM SHA256 核对结果
- 记录外部 IdP 存量控制面与 7 个基础设施 Peer（Rootless Canary、Control Routing Peer、云 VPC Routing Peer、Kubernetes 双节点 DaemonSet、单副本定向公网出口 Deployment、Linux RPM 跳板客户端）的真实分阶段升级与联合回归证据
- 将跨 Agent 技能目录统一收归到 `.agents/skills/netbird-network-operator/`（由于最新 Claude Code 已原生支持 `.agents/skills/` 发现，移除 `.claude/skills/` 重复兼容目录），同步更新 `AGENTS.md`、`README.md`、`docs/README.md`、`docs/maintenance/documentation-governance.md` 与 `ADR-005`
- 补齐 `docs/operations/mac-rdp-netbird-stability-runbook.md`（macOS Windows App `0x204`、Relay 固定、RDP TCP-only 与回滚）并在 `remote-development-timeouts.md`、`docs/README.md` 与 Skill 场景路由建立入口
- 在 `legacy-external-idp-upgrade.md` 与 `upstream-version-status.md` 补充 `v0.79.0` Caddy legacy gRPC `33073` 拆分规则、`v0.81.0..v0.84.1` 关键变更（CLI 参数边界收紧、`NB_*` 优先、Rosenpass 弃用、Linux ACL `DROP` 前移至 prerouting、Embedded VNC 默认关闭），以及 `v0.83 -> v0.84` `default.json` 重写后基于 `PrivateKey` 哈希的连续性验收
- 在 `operations-playbook.md` 与 Skill 脱敏实战经验中沉淀宿主机环境排障：Ubuntu 26.04 / `systemd 259` SSH 登录 OSC 3008 乱码（`/etc/tmpfiles.d/20-systemd-osc-context.conf` mask）、`skopeo` 精确摘要离线镜像分发、单文件 bind mount 原地修改保持 `inode`、代理/`NO_PROXY` 与 `limits.conf` 冲突排查及非容器运行时安全更新拆分策略
- 更新 `scripts/validate-docs.sh`：验证 `.agents/skills/` 单入口并禁止 `.claude/skills/` 回流，更新 `v0.84.1` / `v2.100.0` 基线断言与旧版本 `stale` 检查

## 0.7.0 - 2026-11-20

- 强化 NetBird 操作 Skill 的生产升级流程，包括独立管理入口、版本与制品核对、数据库备份、分批切换和真实流量回滚验收。
- 沉淀宽规则等效迁移、堡垒机端到端验收和备用 Routing Peer 的 SNAT 验证。
- 补充宿主机内核与发行版升级、云厂商软件包保留、Kubernetes 节点排空预检及客户端更新清点。

- 稳定基线更新至 NetBird `v0.78.2`、Dashboard `v2.92.0`，补充官方制品与五个在用 Routing Peer 的分阶段升级证据
- README、部署说明及安全组文档明确 TCP/UDP 独立规则、Routing Peer 实际 WireGuard 直连端口与 Relay/HTTP3 端口归属
- 新增独立 Relay QUIC + Caddy 运维手册和文件证书续期校验/单服务重载示例，保留 WebSocket 回退与局部回滚
- 新增远程开发超时分层诊断：TCP/应用响应分离、定向包头、命名空间内计数增量、旧内核 PAWS 与共同中继链路排查
- 同步操作 Skill、监控和升级经验，校验当前版本基线与关键端口说明；明确 P2P 应用测试不等于强制中继性能测试

## 0.6.0 - 2026-08-23

- 将官方稳定基线更新到 NetBird `v0.77.1`，Dashboard 保持 `v2.91.1`；记录
  release、peeled tag commit、安装资产与 Docker 多架构 manifest 核对结果
- 明确本轮未执行 `v0.77.1` 真实生产升级，保留 `v0.77.0` 的历史实测证据，不把
  文档和制品核对误报为服务端、Routing Peer 或客户端验收
- 补充 `getting-started.sh` 无交互新装变量、必填项、默认反向代理、NetBird
  Proxy / CrowdSec 开关，并强调该入口不是存量环境升级命令
- 更新 combined server、Standalone / Kubernetes Routing Peer、定向出口与
  Windows MSI 示例到 `0.77.1`，同时把已重定向的官方文档链接改为规范路径
- 同步 One-off Setup Key 与 `usage_limit`、Policy API `ports` /
  `port_ranges` 互斥契约，以及 Windows 路由、NRPT 和 Android Posture 兼容说明
- 加固升级手册：固定目标镜像、保留升级前后清单、同步 Management 与 Reverse
  Proxy 版本，并阻止在存储迁移后盲目只降级二进制
- 完善 Reverse Proxy 与客户端接入案例的授权、非授权、真实协议、转发头信任
  边界和回滚闭环；更新 Relay TCP/443 WebSocket 与 UDP/443 QUIC 口径
- 扩展文档校验，阻止旧稳定版本、旧上游 commit 和已迁移官方链接重新进入当前
  操作指南

## 0.5.0 - 2026-08-19

- 新增 `netbird-network-operator` 跨 Agent Skill，把仓库案例和脱敏实战经验组织为盘点、设计、预览、执行、验证、凭据收尾和回滚闭环
- 增加 Codex 仓库级 `.agents/skills/` 权威入口、Claude Code `.claude/skills/` 兼容入口和 OpenAI UI 元数据，避免维护两套漂移规则
- 将 NetBird Public API、官方 `community.ansible_netbird`、已登录 Dashboard、SSH / Docker / Kubernetes / 客户端 CLI 纳入统一执行面选择
- 新增 Chrome 控制台专项工作流，要求复用用户现有已登录会话，覆盖 Groups、Policies、Networks、Routes、Setup Keys、Users 等页面盘点和精确复核
- 明确浏览器控制面成功不等于网络打通，必须继续验证授权与非授权来源、真实协议、客户端路由、Routing Peer 计数、目标侧来源 IP 和无关业务无回归
- 沉淀团队权限收敛、定向公网出口、Standalone / Kubernetes Routing Peer、Legacy 外部 IdP 升级、Setup Key 生命周期和应用错误归属等脱敏实战经验
- 新增 ADR-005，固定跨 Agent 单一权威 Skill、授权门、幂等执行、Chrome 会话约束和数据面完成标准
- 扩展文档校验，检查 Agent Skill frontmatter、名称、描述、Claude 兼容入口和 `agents/openai.yaml` 元数据

## 0.4.0 - 2026-08-17

- 将多用途 Docker 主机上的 Routing Peer 默认网络从 host 改为独立 bridge，并
  强制校验 Userspace 数据面，避免旧内核 nftables / iptables 冲突影响业务容器
- 增加业务容器 DNS、SNAT、TCP 和重启次数的变更前后回归，以及只停止 Routing
  Peer 的最小化故障隔离步骤
- 明确 `Netstack` 不等于宿主机网络命名空间隔离，公网 IP 可用也不等于 VPN
  数据面可用
- 增加客户端本地 LAN 与远端大网段重叠的最长前缀陷阱，以及 `/32`、传输计数和
  抓包联合验收方法
- 新增 Kubernetes 定向公网资源固定出口案例，覆盖精确 IP / Domain Resource、
  单节点固定公网出口、同机 Docker WireGuard 共存、一次性 Setup Key 和身份复用
- 新增 ADR-004，固定“定向资源而非全局 Exit Node”、单副本 `Recreate`、独立
  身份目录、Userspace 数据面和只缩容 Routing Peer 的回滚决策
- 补充授权客户端、非授权客户端、目标侧来源 IP、Routing Peer 计数和宿主机 /
  集群无回归联合验收，明确公网目标直接可达不能证明策略泄漏
- 更新 2026-08-17 上游稳定版基线：NetBird `v0.77.0`、Dashboard `v2.91.1`
- 记录 `v0.77.0` 真实升级验证：Legacy 外部 IdP 控制面最小重建、固定镜像同步到
  私有仓库、Standalone 与 Kubernetes Routing Peer 逐个升级，以及 Ready 后资源
  收敛和授权客户端传输计数复核
- 扩展文档校验，阻止 Kubernetes NetBird 生产 YAML 使用 host 网络、定向出口
  代码块配置默认路由以及旧稳定版重新进入当前文档

## 0.3.0 - 2026-08-13

- 新增 Kubernetes 集群内 Routing Peer 生产运维手册，覆盖 Operator / VM / 手工 DaemonSet 选型、双节点独立身份、短期受限 Setup Key、节点标签、持久化和分阶段发布
- 新增 Pod IP、ClusterIP、远端 NodePort、Pod 外联与监控 remote-write 联合回归，明确 DNS 成功不等于 TCP、SNAT 和应用链路正常
- 增加 CentOS 7、旧内核、legacy iptables / nftables 冲突诊断与 `NB_USE_NETSTACK_MODE=true` 兼容路径，并说明吞吐取舍和适用边界
- 增加单节点快速隔离、声明式恢复、首次注册后清理 Secret / Setup Key，以及不重启 CNI、kube-proxy、业务 Pod 的排障原则
- 新增 ADR-003，固定 Kubernetes Routing Peer 的安全选型、分阶段上线、独立身份、监控验证和兼容数据面决策
- 重构 K8S 场景的集群内方案，移除“Deployment 直接扩到 3 副本即生产 HA”的简化表述，改为 Operator 优先和完整运维手册入口
- 扩展监控与 AI agent 操作规范，要求同时验证 NetBird 状态、原有集群网络和业务监控数据面
- 更新 2026-08-13 上游稳定版基线：NetBird `v0.76.3`、Dashboard `v2.90.10`
- 增强文档校验，阻止旧稳定版、旧 Kubernetes 官方路径、真实 Setup Key、明文 Setup Key Secret 和生产 `latest` 镜像回流
- 新增云 VPC 容器化 Routing Peer 实操手册，覆盖独立 Compose、固定镜像、持久身份、Setup Key 清除、旧 Compose v1 重建、双云验收和回滚
- 补充 Setup Key 过期不影响已注册 Peer、用户授权需核对实际设备分组，以及 Routing Peer 自身地址需要独立输入链路策略的说明
- 新增 Legacy 外部 IdP 架构升级、备份校验、分阶段发布和回滚手册
- 新增 VPC `/32` 精确授权、域名资源兜底、策略验收和 WireGuard 共存案例
- 新增 Windows、macOS、Linux 客户端安装、升级与一次性 Setup Key 接入手册
- 明确生产 Compose 镜像固定标签、Routing Peer 独立项目和注册密钥生命周期规范
- 新增 ADR-002，记录固定镜像版本和隔离 Routing Peer 的长期决策
- 将文档校验器改为 Python 实现，并新增 PR / main 自动校验工作流
- 扩写 K8S 场景文档，补充路由节点方案、集群内 Deployment YAML、RBAC YAML、kubeconfig、验证与回滚步骤
- 扩写 OpenVPN 替代、白名单系统、Exit Node / Reverse Proxy、多云互通和进阶最佳实践案例为可执行手册
- 更新 `docs/selfhosted/upstream-version-status.md`，集中说明官方 release、上游 HEAD、RC 标签和 `v0.73` 系列升级注意点
- 增补 Docker Compose 配置修改 SOP，覆盖备份、域名、端口、重启验证和回滚步骤
- 增补运维排障 SOP 与路由节点安全组说明
- 新增 `AGENTS.md`，为后续 AI agent 和维护者提供仓库定位、升级流程、文档规范和校验命令
- 新增维护文档、场景模板与 `scripts/validate-docs.sh`，支持持续升级和文档质量校验
- 新增身份源/MFA、设备姿态、Setup Key 自动化、托管 K8S 云厂商 4 个进阶场景文档
- 新增监控审计、灾备恢复演练、持续演进路线图与 ADR 决策记录
- 美化 README 首页，新增项目徽章、适用人群、项目亮点和搜索关键词
- 移除仓库中的 legacy 配置模板与 legacy 文档入口
- 新增场景化实践手册与运维 Playbook
- 增加安全、贡献与版本维护规范文件
- 调整为“官方脚本生成 + 配置文件二次配置”主线
- 增补服务器端 Docker Compose 配置速查与 K8S 例外场景说明
- 明确不依赖本地定制脚本，默认只变更配置文件参数
- 增补阿里云安全组配置说明与端口用途解释

## 2026-03-24

### Added

- 补充《NetBird 自建部署与实践手册》并重构 `README.md`
- 新增文档目录：
  - `docs/selfhosted/`
  - `docs/cases/`
  - `docs/operations/`
- 新增并落地 6 个场景文档（OpenVPN 替代、白名单接入、K8S 接入、出口与代理、多云互通、官方推荐高级实践）
- 新增仓库治理文档：`SECURITY.md`、`CONTRIBUTING.md`

### Changed

- `部署说明.md` 改为新版优先入口
- 统一文档口径为“官方脚本生成 + Docker Compose 配置文件二次配置”

### Fixed

- 将旧版 README 的过时部署链路与兼容事实明确化，避免直接误导新用户
- 修正文档中对新版生成文件名、安装入口与备份对象的混用问题
- 修正新手用户最容易遗漏的阿里云安全组与端口开放说明
