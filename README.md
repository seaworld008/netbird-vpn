# NetBird 自建部署与实践手册

[![NetBird](https://img.shields.io/badge/NetBird-v0.84.1-00A3FF?logo=wireguard&logoColor=white)](https://github.com/netbirdio/netbird/releases/tag/v0.84.1)
[![中文文档](https://img.shields.io/badge/docs-%E4%B8%AD%E6%96%87%E5%AE%9E%E8%B7%B5%E6%89%8B%E5%86%8C-brightgreen)](docs/README.md)
[![Self Hosted](https://img.shields.io/badge/self--hosted-Docker%20Compose-2496ED?logo=docker&logoColor=white)](docs/selfhosted/quickstart-modern.md)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-ready-326CE5?logo=kubernetes&logoColor=white)](docs/cases/03-kubernetes-connectivity.md)
[![Zero Trust](https://img.shields.io/badge/Zero%20Trust-access%20control-7C3AED)](docs/cases/08-device-posture-and-zero-trust.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-FF69B4)](CONTRIBUTING.md)

> NetBird self-hosted VPN / Zero Trust / WireGuard / Kubernetes / Docker Compose 中文实践手册。

这个仓库面向想要自建、学习和落地 NetBird 的团队和个人，目标是做成一份“入门 + 进阶 + 实战”的用户手册。它重点解决三件事：

- 如何按官方脚本快速完成部署
- 如何在 `docker-compose` 场景下理解和修改配置
- 如何把 NetBird 用到真实业务场景里，而不是只停留在“安装成功”

在 AI 时代，越来越多的多 Agent 系统、自动化任务和开发工具，需要稳定、安全、可审计地访问内网资源、测试环境、K8S 集群和多云网络。这个仓库想做的，就是把这条网络接入链路讲清楚、落到实处，让 NetBird 不只是“能装起来”，而是真的能支撑 AI 时代的协作和自动化需求。

本仓库的定位很明确：

- 服务端以官方脚本生成结果为准
- 服务端部署方式统一按 `docker-compose`
- 文档重点放在“配置说明 + 场景落地 + 运维说明”
- 场景文档按“原理、配置、验证、排障、回滚、扩展”组织，尽量让新手复制示例后能跑通
- 最近一次上游版本核对：2026-12-03，官方最新稳定版为 NetBird `v0.84.1`、Dashboard `v2.100.0`

## 适合谁

- 想自建 NetBird VPN / Zero Trust 网络的新手。
- 正在从 OpenVPN、传统堡垒机或固定 IP 白名单迁移的团队。
- 需要安全访问 K8S、数据库、内网后台、多云 VPC 的 DevOps / SRE。
- 想让 AI Agent、CI Runner、自动化任务安全访问内网资源的工程团队。
- 想持续跟进 NetBird 官方升级、维护中文实践文档的贡献者。

## 项目亮点

- 中文优先，面向新手，步骤尽量可复制。
- 以官方脚本和 Docker Compose 为自建主线，不维护魔改安装器。
- 覆盖 OpenVPN 替代、白名单系统、K8S、多云、Exit Node、Reverse Proxy、IdP、MFA、Posture Checks、Setup Keys。
- 每个核心场景都尽量包含验证、排障和回滚，避免“装完但不会用”。
- 内置跨 Agent 的 `netbird-network-operator` Skill，可让 Codex、Claude Code 等工具盘点、设计并执行 NetBird 网络与访问策略。
- 支持复用用户现有、已登录的 Chrome NetBird 控制台页面完成配置，并继续用客户端、路由节点和目标侧证据验收数据面。
- 内置 `AGENTS.md`、路线图、ADR 和校验脚本，方便后续 AI agent 持续维护。

## 一、推荐阅读顺序

如果你是第一次打开这个仓库，建议直接从这里开始：

### 部署

- [官方部署说明（新手优先）](docs/selfhosted/quickstart-modern.md)
- [NetBird 上游版本状态](docs/selfhosted/upstream-version-status.md)
- [服务器端配置速查](docs/selfhosted/docker-compose-config-cheatsheet.md)

### AI Agent 自动配置

- [NetBird Network Operator Skill](.agents/skills/netbird-network-operator/SKILL.md)：从只读盘点、Groups / Policies、Networks / Resources、Routing Peers、Setup Keys 到验证和回滚的完整闭环。
- Codex：从仓库根目录启动后，可直接使用 `$netbird-network-operator`，也可让 Codex 根据请求自动触发。
- Claude Code：最新 Claude Code 已原生兼容 `.agents/skills/`，从仓库根目录启动后即可直接发现并使用 `/netbird-network-operator`（仓库已合并为单一 `.agents/skills/` 权威入口，无需维护额外兼容目录）。
- 需要直接操作控制台时，可以明确说“使用我现有已登录的 Chrome NetBird 页面配置”；Agent 应复用该会话，不新开浏览器。
- [Agent 自动配置安全模型](docs/decisions/ADR-005-agent-assisted-netbird-automation.md)：执行面、授权门、数据面证据和持续维护原则。

### 场景案例

- [案例 1：用 NetBird 替代 OpenVPN](docs/cases/01-openvpn-replacement.md)：远程办公接入企业内网
- [案例 2：企业内网白名单系统接入](docs/cases/02-whitelisted-system-access.md)：敏感后台最小权限访问
- [案例 3：本地办公打通云上 K8S 集群网络](docs/cases/03-kubernetes-connectivity.md)：API Server、Pod、Service 网络
- [案例 4：统一出口与代理发布入口](docs/cases/04-exit-node-and-proxy.md)：Exit Node、Reverse Proxy、临时 expose
- [案例 5：打通多云内网](docs/cases/05-multi-cloud-connectivity.md)：阿里云 / 华为云 / AWS / GCP / Azure 互通
- [案例 6：NetBird 进阶最佳实践手册](docs/cases/06-official-advanced-scenarios.md)：策略、域名、Setup Key、高可用、审计
- [案例 7：身份源、用户生命周期与 MFA](docs/cases/07-identity-provider-and-mfa.md)：本地用户、企业 IdP、组同步、离职回收
- [案例 8：设备姿态检查与 Zero Trust](docs/cases/08-device-posture-and-zero-trust.md)：客户端版本、系统、网络、进程检查
- [案例 9：Setup Key 自动化接入](docs/cases/09-automation-with-setup-keys.md)：Cloud-init、Ansible、Terraform、CI Runner
- [案例 10：托管 K8S 云厂商专项](docs/cases/10-managed-kubernetes-clouds.md)：ACK、EKS、GKE、AKS 落地差异
- [案例 11：精确授权 VPC 内网资源](docs/cases/11-precision-vpc-access.md)：按 `/32` 授权、域名资源、策略验收与 WireGuard 共存
- [案例 12：客户端安装、升级与 Setup Key 接入](docs/cases/12-client-platform-onboarding.md)：Windows、macOS、Linux 标准操作
- [案例 18：Kubernetes 定向公网资源固定出口](docs/cases/18-kubernetes-targeted-public-egress.md)：指定公网 IP / 域名、固定白名单出口、WireGuard 共存和无回归验收

### 运维

- [阿里云安全组与端口说明](docs/operations/firewall-and-hardening.md)
- [Relay QUIC 与 WebSocket 配置、证书续期](docs/operations/relay-quic-runbook.md)
- [远程开发间歇超时的分层排查与验收](docs/operations/remote-development-timeouts.md)
- [macOS Windows App 远程桌面稳定性手册](docs/operations/mac-rdp-netbird-stability-runbook.md)
- [日常运维与故障排查](docs/operations/operations-playbook.md)
- [云 VPC 容器化 Routing Peer 运维手册](docs/operations/containerized-routing-peer-runbook.md)
- [Kubernetes 集群内 Routing Peer 生产运维手册](docs/operations/kubernetes-routing-peer-runbook.md)
- [监控、审计与持续巡检](docs/operations/monitoring-and-audit.md)
- [自建 NetBird 灾备与恢复演练](docs/operations/disaster-recovery-drill.md)
- [Legacy 外部 IdP 部署升级与回滚](docs/operations/legacy-external-idp-upgrade.md)

### 持续维护

- [NetBird 上游升级跟踪与兼容维护流程](docs/maintenance/upstream-upgrade-workflow.md)
- [文档治理与质量标准](docs/maintenance/documentation-governance.md)
- [NetBird 文档持续演进路线图](docs/maintenance/roadmap.md)
- [新增场景文档模板](docs/templates/case-template.md)
- [文档运营模型决策记录](docs/decisions/ADR-001-documentation-operating-model.md)
- [固定镜像版本与隔离 Routing Peer 决策](docs/decisions/ADR-002-pinned-images-and-routing-peer-isolation.md)
- [Kubernetes Routing Peer 安全发布决策](docs/decisions/ADR-003-kubernetes-routing-peer-safety-model.md)
- [定向公网出口隔离决策](docs/decisions/ADR-004-targeted-public-egress-routing-peer-isolation.md)
- [Agent 自动配置安全模型](docs/decisions/ADR-005-agent-assisted-netbird-automation.md)
- [AI Agent 维护说明](AGENTS.md)

## 二、快速开始

### 1. 准备域名

NetBird 自建主线部署必须使用公网域名。

要求：

- 域名必须能解析到你的服务器公网 IP
- 本手册生产主线采用域名和 HTTPS；官方脚本另有 `use-ip` 的 HTTP 模式，不能将其当作本文的可信 TLS 部署路径
- **在中国大陆地区服务器使用，必须使用已完成 ICP 备案的公网域名**（中国香港/澳门/台湾及海外服务器无需备案，但同样建议使用公网域名）

```bash
export NETBIRD_DOMAIN=netbird.example.com
```

`netbird.example.com` 只是文档保留域名。`v0.84.1` 官方脚本会主动拒绝这个原样
占位符；继续前必须把它替换成已解析到服务器的真实 FQDN。

### 2. 执行官方脚本

```bash
curl -fsSL https://github.com/netbirdio/netbird/releases/latest/download/getting-started.sh | bash
```

本仓库最近核对到的官方最新稳定版是 NetBird `v0.84.1`，Dashboard `v2.100.0`。首次安装脚本仍以 `releases/latest` 为入口；生产 Compose 中的镜像必须固定到经过验证的明确标签，见 [NetBird 上游版本状态](docs/selfhosted/upstream-version-status.md)。

### 3. 首次打开管理界面

```text
https://netbird.example.com
```

新版官方主线默认会进入 `/setup` 页面，由你自己创建第一个管理员账号。

客户端下载入口：

```text
https://docs.netbird.io/get-started/install
```

## 三、这个仓库能帮你什么

如果你已经按官方脚本完成部署，这个仓库主要帮你补齐下面这些内容：

- 服务端配置文件该怎么看、该改哪些
- 阿里云安全组应该怎么开
- 用 NetBird 替代 OpenVPN 的具体做法
- 企业白名单系统怎么接入
- K8S 集群、Pod 网段、本地办公网络怎么打通
- 多云内网互通怎么落地
- Exit Node 和 Reverse Proxy 这些能力什么时候用、怎么配

## 四、基础端口说明

NetBird 主线部署里，最常用的对外端口如下：

| 协议 | 端口 | 作用 |
| --- | --- | --- |
| TCP | 80 | HTTP、证书申请、跳转 |
| TCP | 443 | Dashboard、管理入口、Relay WebSocket、Web 登录 |
| UDP | 3478 | STUN，用于 NAT 探测和协商连接 |
| UDP | 443 | 条件项：原生 Relay QUIC；必须由 Relay 的 QUIC 监听接收，Caddy HTTP/3 不是等价替代 |
| UDP | 51820（以实际监听为准） | Routing Peer 的 WireGuard 直连入口；开在实际路由节点，不是所有控制面主机 |

如果你是第一次部署，至少先确保：

- `80/tcp`
- `443/tcp`
- `3478/udp`

这三条已放通。

如果要通过有公网入口的 Routing Peer 稳定访问内网，还应核对其实际 WireGuard
监听端口（常见为 `51820/udp`）、容器映射、宿主机防火墙与云安全组。`TCP
49152–65535` 不会放行 `UDP 51820`。仅显示 `Connected` 不能证明已走直连；
用 `netbird status -d` 检查 `P2P` / `Relayed` 和 Relay 的 `via quic` / `via ws`。

## 五、阿里云安全组怎么开

如果你使用阿里云 ECS，安全组最少添加下面几条“入方向”规则：

| 方向 | 协议 | 端口范围 | 授权对象 | 作用 |
| --- | --- | --- | --- | --- |
| 入方向 | TCP | 80/80 | `0.0.0.0/0` | 证书申请、HTTP 跳转 |
| 入方向 | TCP | 443/443 | `0.0.0.0/0` | Dashboard、HTTPS 管理入口和 Relay WebSocket |
| 入方向 | UDP | 3478/3478 | `0.0.0.0/0` | STUN |
| 入方向 | UDP | 443/443 | `0.0.0.0/0` | 条件项：已启用并正确映射的 Relay QUIC |
| 入方向 | UDP | 51820/51820（示例） | 按客户端来源规划 | Routing Peer 实际 WireGuard 监听；仅加在承载该 Peer 的节点 |

新手最容易漏掉的是：

- 只开了 `443/tcp`，没开 `3478/udp`
- 域名解析好了，但 `80/tcp` 没开，导致证书失败
- 把 TCP 大端口范围误认为也允许 UDP，漏放 Routing Peer 的直连端口
- 放行 UDP 443 后仍由 HTTP/3 接收，Relay 没有 TLS/QUIC 监听

更详细的填写说明见：

- [阿里云安全组与端口说明](docs/operations/firewall-and-hardening.md)

## 六、域名、备案与公网 IP 要求

这是自建主线里最容易被忽略的一点：

- **中国大陆地区服务器必须使用公网域名并完成 ICP 备案**：控制面提供标准 HTTP/HTTPS Web 服务，国内法规与云厂商网关会阻断未备案域名及裸 IP 对 `80/443` 的公网访问；改用非标端口在境内仍存在未备案合规风险，不建议用于正式环境。
- **中国香港 / 澳门 / 台湾及海外服务器无需备案**：买一个普通公网域名解析到服务器公网 IP，即可直接走官方 `getting-started.sh` 主线。
- **默认主线不支持裸 IP 与明文 HTTP**：官方脚本会校验域名，`use-ip` 分支在云主机 VPC 网卡上易抓取内网 IP 且与默认 Traefik HTTPS 模板冲突；浏览器 OIDC 登录依赖的 `crypto.subtle` 要求 HTTPS（或 `localhost`）安全上下文，且 NetBird Reverse Proxy 依赖泛域名（`*.domain`）。
- **公网 IP 边界**：跨网互联下控制面服务器需要至少一个公网可达入口（供 Management/Signal、STUN 与 Relay 使用），接入的内网节点和办公终端本身不需要公网 IP。
- 非大陆服务器在极端无域名情况下的替代方案（Let's Encrypt 短周期 IP 证书或私有 CA 自签证书）及完整边界说明，见 [官方部署说明](docs/selfhosted/quickstart-modern.md)。

## 七、仓库结构

```text
.
├── README.md
├── 部署说明.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── AGENTS.md
├── .agents/
│   └── skills/
│       └── netbird-network-operator/
│           ├── SKILL.md
│           ├── agents/openai.yaml
│           └── references/
├── scripts/
│   └── validate-docs.sh
└── docs/
    ├── selfhosted/
    │   ├── quickstart-modern.md
    │   ├── upstream-version-status.md
    │   └── docker-compose-config-cheatsheet.md
    ├── cases/
    │   ├── 01-openvpn-replacement.md
    │   ├── 02-whitelisted-system-access.md
    │   ├── 03-kubernetes-connectivity.md
    │   ├── 04-exit-node-and-proxy.md
    │   ├── 05-multi-cloud-connectivity.md
    │   ├── 06-official-advanced-scenarios.md
    │   ├── 07-identity-provider-and-mfa.md
    │   ├── 08-device-posture-and-zero-trust.md
    │   ├── 09-automation-with-setup-keys.md
    │   ├── 10-managed-kubernetes-clouds.md
    │   ├── 11-precision-vpc-access.md
    │   ├── 12-client-platform-onboarding.md
    │   └── 18-kubernetes-targeted-public-egress.md
    ├── operations/
    │   ├── containerized-routing-peer-runbook.md
    │   ├── kubernetes-routing-peer-runbook.md
    │   ├── firewall-and-hardening.md
    │   ├── operations-playbook.md
    │   ├── monitoring-and-audit.md
    │   ├── relay-quic-runbook.md
    │   ├── relay-certificate-refresh.md
    │   ├── remote-development-timeouts.md
    │   ├── mac-rdp-netbird-stability-runbook.md
    │   ├── disaster-recovery-drill.md
    │   └── legacy-external-idp-upgrade.md
    ├── maintenance/
    │   ├── upstream-upgrade-workflow.md
    │   ├── documentation-governance.md
    │   └── roadmap.md
    ├── decisions/
    │   ├── ADR-001-documentation-operating-model.md
    │   ├── ADR-002-pinned-images-and-routing-peer-isolation.md
    │   ├── ADR-003-kubernetes-routing-peer-safety-model.md
    │   ├── ADR-004-targeted-public-egress-routing-peer-isolation.md
    │   └── ADR-005-agent-assisted-netbird-automation.md
    └── templates/
        └── case-template.md
```

## 八、官方文档入口

- 官方文档首页：https://docs.netbird.io/
- 官方客户端安装入口：https://docs.netbird.io/get-started/install
- 自建快速开始：https://docs.netbird.io/selfhosted/selfhosted-quickstart
- 自建反向代理说明：https://docs.netbird.io/selfhosted/external-reverse-proxy
- 配置文件参考：https://docs.netbird.io/selfhosted/maintenance/configuration-files
- 本地身份管理说明：https://docs.netbird.io/selfhosted/identity-providers/local
- 访问控制文档：https://docs.netbird.io/manage/access-control/manage-network-access
- 设备姿态检查：https://docs.netbird.io/manage/access-control/posture-checks
- Setup Keys：https://docs.netbird.io/manage/peers/register-machines-using-setup-keys
- Public API 与 Service Users：https://docs.netbird.io/manage/public-api
- 自托管自动初始化：https://docs.netbird.io/selfhosted/automated-setup
- 官方 Ansible 配置：https://docs.netbird.io/selfhosted/iac/ansible
- Kubernetes Operator：https://docs.netbird.io/use-cases/kubernetes
- Networks 资源与路由：https://docs.netbird.io/manage/networks

## 九、仓库说明

- [文档目录索引](docs/README.md)
- [开源协作说明](CONTRIBUTING.md)
- [安全响应流程](SECURITY.md)
- [NetBird Network Operator Skill](.agents/skills/netbird-network-operator/SKILL.md)
- [AI Agent 维护说明](AGENTS.md)
- [版本变更记录](CHANGELOG.md)
