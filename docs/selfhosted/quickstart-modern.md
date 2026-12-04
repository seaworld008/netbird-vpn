# 自建部署：官方推荐路径（getting-started.sh）

> 适用版本：NetBird 官方脚本当前最新版。最近核对时间为 2026-12-03，官方最新稳定版为 NetBird `v0.84.1`、Dashboard `v2.100.0`。

## 0. 核心约束（先确认）

- 服务器端统一采用 **Docker Compose**。你们不改造脚本，仅依赖官方脚本生成初始文件，再改配置文件。
- 需要 IdP/用户体系按需求再决定，默认优先本地用户。

## 1. 部署目标

- 新建一套可稳定对外提供访问的 NetBird 服务。
- 默认支持内置用户模型，减少额外 IdP 依赖。
- 提供统一出口（Dashboard/API/Client）访问链路。

## 2. 前置要求

- Linux VPS（公有云/自有机房都可）
- 公网域名，且已解析到服务器公网 IP
- 端口 `80/tcp`、`443/tcp`、`3478/udp` 可被公网访问
- 公网 Routing Peer 的实际 WireGuard UDP 端口（常见 `51820`）已单独核对；
  控制面主机没有运行 Peer 时不需要为此一律开放该端口
- 如需 QUIC，确认 UDP 入口确实到达 Relay，而非反向代理的 HTTP/3，见
  [QUIC 运维手册](../operations/relay-quic-runbook.md)
- Docker 与 compose 插件可用
- `curl`、`jq`

### 2.1 域名、备案与公网 IP 要求（上线前必读）

1. **中国大陆地区服务器（必须准备公网域名并完成 ICP 备案）**：
   - NetBird 控制面（Dashboard、OAuth2/OIDC 登录、Management API、Relay WebSocket）对外提供标准 HTTP/HTTPS Web 服务。按国内法规，中国大陆境内服务器通过域名对外提供 Web 服务**必须完成 ICP 备案**。
   - 阿里云、腾讯云、华为云等大陆节点会对**未备案域名访问 `80/443` 端口**直接拦截，多数云厂商对**裸公网 IP 访问 `80/443`** 同样会阻断或触发合规限制。即使改用非标端口，在大陆境内仍存在未备案合规风险，随时可能被巡检整改，不建议作为正式方案。
2. **为什么默认主线不支持裸公网 IP 与明文 HTTP**：
   - 当前 `v0.84.1` 官方 `getting-started.sh` 会直接拒绝裸 IP；脚本虽然保留了 `use-ip` 分支，但在云主机 VPC 环境下默认抓取的是内网网卡 IP，且内置 Traefik 模板仍强制跳 HTTPS 与常规证书申请，无法直接开箱运行。
   - 现代浏览器要求 Dashboard OIDC PKCE 登录依赖的 Web Crypto API（`window.crypto.subtle`）运行在 **HTTPS（或 `localhost`）** 安全上下文中，公网明文 HTTP 会导致控制台登录异常，并明文暴露登录凭证、Token、Setup Key 与控制面信令。
   - NetBird Reverse Proxy 依赖泛域名（`*.domain`），裸 IP 无法使用；缺少域名解耦时，后续更换服务器 IP 需逐台重配客户端 Management URL。
3. **中国香港 / 澳门 / 台湾及海外服务器（免备案）与无域名替代边界**：
   - **首选做法**：不需要 ICP 备案，购买普通公网域名并解析到服务器公网 IP，直接按下方官方 `getting-started.sh` 主线部署，全平台客户端（含 iOS/Android）零额外配置。
   - **仅限非大陆服务器、且坚持只有公网 IP 时的非主线替代方案**：
     - **`80/tcp` 或 `443/tcp` 公网直通时**：使用外部反向代理（如 Caddy 配置 `profile shortlived`，或 Nginx + `acme.sh --preferred-profile shortlived --ip-address 203.0.113.20`）申请 **Let's Encrypt 免费 IP 地址证书**（短周期 6 天，仅支持 `http-01` / `tls-alpn-01`，不支持 `dns-01`），并将 `config.yaml` 中的 `exposedAddress`、`auth.issuer`、`dashboardRedirectURIs` 与 `dashboard.env` 统一改为 `https://203.0.113.20`（或显式带上 `:443`）。该方式需做好 6 天自动续期监控，且不支持 NetBird Reverse Proxy、换 IP 迁移成本高。
     - **仅限个人测试或受控内网**：使用外部反代 + 私有 CA 签发带 IP SAN（`IP:203.0.113.20`）的自签证书；若改用非标 HTTPS 端口（如 `8443`），`config.yaml` 的 `exposedAddress`、`auth`、`dashboard.env` 与客户端接入参数 `-m https://203.0.113.20:8443` 须保持一致。缺点是每台客户端设备（含 iOS/Android）都必须手动安装并信任私有 Root CA，不建议用于团队生产。
4. **公网 IP 边界（哪些节点需要公网 IP）**：
   - 跨网互联场景下，控制面服务器至少需要一个公网可达入口（供 Management/Signal、STUN `3478/udp` 与打洞失败后的 Relay 使用）；
   - 接入的内网服务器、K8S 节点和办公终端本身不需要公网 IP，出向连入即可。

## 3. 部署入口（官方唯一入口）

交互式首次安装：

`netbird.example.com` 是文档占位符，`v0.77.1` 脚本会拒绝原样值。执行前必须
替换为已解析到服务器的真实 FQDN。

```bash
export NETBIRD_DOMAIN=netbird.example.com
curl -fsSL https://github.com/netbirdio/netbird/releases/latest/download/getting-started.sh | bash
```

> 我们的策略：本地不维护自定义部署脚本。官方脚本负责“创建/更新模板”，我们只维护“配置文件可读性和配置一致性”。

脚本会要求选择反向代理。当前官方选项为内置 Traefik、现有 Traefik、Nginx、
Nginx Proxy Manager、外部 Caddy 和其他手工代理；内置 Traefik 是默认项。随后
还可能询问是否启用 NetBird Proxy 与 CrowdSec。不要在不了解公网暴露范围时直接
启用可选代理服务。

### 3.1 `v0.77.1` 无交互新装

`v0.77.1` 起，官方脚本可以从环境变量读取所有提示项，适合 cloud-init、CI 或
Terraform `remote-exec`。这是“全新安装或重新生成配置”的入口，不是现有生产
环境的升级命令。运行前必须把示例域名和邮箱换成自己的值：

```bash
set -euo pipefail

INSTALLER="$(mktemp)"
cleanup_installer() {
  rm -f "$INSTALLER"
}
trap cleanup_installer EXIT HUP INT TERM

curl -fsSL \
  https://github.com/netbirdio/netbird/releases/latest/download/getting-started.sh \
  --output "$INSTALLER"
chmod 700 "$INSTALLER"

NETBIRD_DOMAIN=vpn.example.com \
NETBIRD_LETSENCRYPT_EMAIL=ops@example.com \
NETBIRD_REVERSE_PROXY_TYPE=0 \
NETBIRD_ENABLE_PROXY=false \
NETBIRD_ENABLE_CROWDSEC=false \
NETBIRD_NON_INTERACTIVE=true \
  bash "$INSTALLER"
```

关键变量：

| 变量 | 无交互要求或默认值 |
| --- | --- |
| `NETBIRD_DOMAIN` | 必填，必须是已解析到服务器的真实 FQDN |
| `NETBIRD_LETSENCRYPT_EMAIL` | 使用内置 Traefik 时必填 |
| `NETBIRD_REVERSE_PROXY_TYPE` | 默认 `0`，即内置 Traefik |
| `NETBIRD_ENABLE_PROXY` | 默认 `false` |
| `NETBIRD_ENABLE_CROWDSEC` | 默认 `false` |
| `NETBIRD_BIND_LOCALHOST_ONLY` | 外部代理类型默认 `true` |
| `NETBIRD_NON_INTERACTIVE` | 设为 `true` 后即使存在 TTY 也不提示 |

布尔变量必须写成字面量 `true` 或 `false`。必填变量缺失时脚本应明确退出，不应
通过补空值继续。自动化系统仍要保存脚本来源、生成文件差异和镜像清单，不要把
“无交互”误解为“无需审查”。

脚本执行后请按 [docker-compose-config-cheatsheet](./docker-compose-config-cheatsheet.md) 做二次配置。

## 4. 首次登录

- Dashboard：`https://netbird.example.com`
- 新版官方主线默认不会在终端输出管理员密码
- 首次访问时会进入 `/setup`
- 在 `/setup` 页面创建第一个管理员账号和密码

## 5. 服务器端只改配置的三步

1. 先确认生成文件
   - `docker-compose.yml`
   - `config.yaml`
   - `dashboard.env`
   - `proxy.env`（仅在启用 NetBird Proxy 时）
   - `caddyfile-netbird.txt` / `nginx-netbird.conf` / `npm-advanced-config.txt`（按反向代理选项生成）

2. 只修改必要字段
   - `NETBIRD_DOMAIN`
   - `config.yaml` 中的监听、STUN、外部服务和存储设置
   - 反向代理入口与证书
   - 管理白名单策略

3. 重启验证

```bash
docker compose pull
docker compose up -d
```

## 6. 与旧模板的关系

本仓库已经移除了 legacy 配置模板。

当前原则是：

- 新建环境完全以官方脚本生成结果为准
- 本仓库只负责解释这些配置文件如何修改和如何用于实际场景

## 7. 当前主线与升级注意点

- `v0.71` 开始支持 IPv6 overlay addressing。升级到 `v0.73` 时，如果是存量环境，仍建议先选测试组启用 IPv6，确认 DNS、ACL、路由、Exit Node 和客户端版本后再扩大范围。
- 不接外部 IdP、使用本地用户的部署，建议在首个管理员账号创建后开启 MFA，并保留备用管理员账号。
- `v0.84.1` 是当前 `releases/latest` 指向的稳定版本；生产环境必须固定镜像标签，并先在测试环境验证后再更新。
- 无交互安装变量（含 `v0.83+` 新增的 `NETBIRD_ENABLE_CROWDSEC_APPSEC`、`NETBIRD_AGENT_NETWORK`）只控制新装配置输入，不会把现有 Compose 自动安全升级到新版本。
- `v0.84.0+` 起客户端与工具边界进一步收紧（`--config` 限于 `run`/`install`/`reconfigure`、移除 `--admin-url`、SSH `--login` 替换为 `--user`/`-u`），自动化脚本应改用 `NB_*` 环境变量与当前子命令参数。
- Reverse Proxy、NetBird Proxy 与 CrowdSec 按官方脚本生成结果和当前 Dashboard
  配置；启用前先定义公网暴露、证书、来源地址和回滚边界。

详细版本核对记录见 [NetBird 上游版本状态](./upstream-version-status.md)。

## 8. 参考

- 官方快速开始：https://docs.netbird.io/selfhosted/selfhosted-quickstart
- 外部反向代理接入说明：https://docs.netbird.io/selfhosted/external-reverse-proxy
- 本地配置说明（官方）：https://docs.netbird.io/selfhosted/maintenance/configuration-files
- 官方升级说明：https://docs.netbird.io/selfhosted/maintenance/upgrade
