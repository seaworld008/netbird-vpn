# macOS Windows App 通过 NetBird 远程桌面稳定性手册

> 本手册处理“macOS 能看到 NetBird、甚至能连通 TCP 3389，但 Windows App 卡在连接中并返回 `0x204`”的场景。示例地址和域名均为文档保留值，不能直接替换生产配置中的其他字段。

## 1. 先判断故障层次

RDP 排障必须按下面顺序区分，不能只看 Dashboard 的在线标志：

| 层次 | 必须看到的证据 | 结论边界 |
| --- | --- | --- |
| 控制面 | Management、Signal 均为 `Connected` | 只能证明客户端能拿到控制配置 |
| Peer 数据面 | 目标 Peer 为 `Connected`，有 `P2P` 或 `Relayed`、最近握手和收发计数 | 才能证明这对 Peer 的隧道正在工作 |
| TCP | `nc -vz -G 5 10.100.1.20 3389` 成功 | 只能证明 TCP 三次握手，不等于 RDP 协议成功 |
| RDP | Windows RDP 会话进入登录或桌面，目标端出现会话事件 | 才能宣布远程桌面可用 |

Dashboard 的 `connected=true` 或“刚刚在线”可能滞后于真实数据面。发生间歇故障时，以两端 `netbird status -d`、最近握手、传输计数和目标端日志为准。

## 2. 典型故障特征

macOS 端常见输出为：

```text
Management: Connected
Signal: Connected
[rels://netbird.example.com:443] is Unavailable or Checking
目标 Peer: Status: Connecting
Last WireGuard handshake: -
Transfer status: 0 B/0 B
```

如果执行一次 `netbird down`、`netbird up` 后，目标变成 `Connected / Relayed`，说明客户端数据面会话或网络映射没有自动重建。不要删除 Peer、清空状态目录或重新使用 Setup Key。

Windows 端如果出现以下组合，故障已经进入 RDP 传输层：

- `RDP-Tcp` 接受了来自 NetBird 地址的 TCP 连接；
- RDP 核心日志没有进入登录会话；
- 连接等待约一分钟后出现 TCP socket error `1236`；
- macOS Windows App 显示 `0x204`。

此时 `ping` 和 `nc` 通过仍不足以证明 RDP 可用。

## 3. 最小恢复动作

### 3.1 macOS 先重建 Peer 会话

保留原 Peer 身份，只重建客户端会话：

```bash
netbird down
sleep 2
netbird up
sleep 15
netbird status -d
```

只有在目标 Peer 显示 `Connected`、连接类型为 `P2P` 或 `Relayed`，且有最近握手后，才继续测试 RDP：

```bash
ping -c 5 10.100.1.20
nc -vz -G 5 10.100.1.20 3389
```

### 3.2 受影响的 Windows Peer 可固定走 Relay

严格限定在已确认存在 P2P/会话抖动的客户端，不要一开始对所有 Peer 全局启用：

```powershell
# 在管理员 PowerShell 中执行
& "$env:ProgramFiles\\NetBird\\netbird.exe" service reconfigure --service-env NB_FORCE_RELAY=true
```

重新连接后应看到：

```text
Connection type: Relayed
Relay server address: rels://netbird.example.com:443
Last WireGuard handshake: <recent>
```

`NB_FORCE_RELAY` 会跳过直连候选，增加 Relay 带宽和延迟，但可以避开不稳定的 NAT/UDP 直连。确认稳定后再评估是否恢复 P2P。

### 3.3 RDP 传输固定为 TCP-only

在 Windows 目标机上先导出以下策略键，再设置 `SelectTransport=1`，并重启 `TermService`：

```powershell
reg export "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services" `
  "C:\Windows\Temp\rdp-transport-before.reg" /y

New-Item -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services" -Force | Out-Null
New-ItemProperty `
  -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services" `
  -Name SelectTransport -PropertyType DWord -Value 1 -Force | Out-Null

Restart-Service TermService -Force
```

`SelectTransport=1` 表示“仅使用 TCP”。它只改变 RDP 的传输选择，不改变 NetBird Policy、Peer 身份或 Windows 防火墙规则。

macOS Windows App 仍卡住时，可在 macOS 端关闭其 UDP side transport：

```bash
defaults write com.microsoft.rdc.macos ClientSettings.EnableAvdUdpSideTransport -bool false
```

完全退出并重新打开 Windows App 后再连接。微软将该项作为 macOS Windows App UDP 可靠性问题的处理开关；当前应用版本和开关名称应以微软文档为准。

## 4. 验收顺序

1. macOS `netbird status -d`：目标 Peer 为 `Connected`，有 `Relayed`、最近握手和非零计数。
2. `ping`：只作为 ICMP 辅助证据，不作为最终验收。
3. `nc`：确认目标 TCP 3389 可以建立连接。
4. Windows RDP：实际进入凭据或桌面界面。
5. Windows 端事件：`Microsoft-Windows-RemoteDesktopServices-RdpCoreTS/Operational` 出现完整会话，而不是只有“接受 TCP 连接”后超时。
6. 连续保持 15 分钟，再断开并重新连接一次，确认 Peer 没有回到 `Connecting`。

Windows 工作组账户应使用明确的本地账户格式，例如 `.\admin` 或 `WORKSTATION\admin`，并使用非空密码。不要把密码写进命令、截图、仓库或运维记录。

## 5. 长期稳定措施

- Management、Signal、Relay、客户端保持同一经过验证的稳定版本；生产镜像使用固定标签，不使用 `latest`。
- Relay 同时验证 TCP/443 WebSocket 和 UDP/443 QUIC；`Available via quic` 只证明 Relay 能握手，仍需用真实 Peer 和 RDP 验收。
- 服务端保留 QUIC UDP 缓冲区持久化配置，并把变更写入主机配置管理，避免重启后丢失。
- 对 macOS 和 Windows 采集 `Peer status`、最近握手、收发字节、Relay 可用性和 RDP 失败事件；不要只监控 Dashboard 的在线数量。
- 对关键设备设置“长时间 `Connecting` 或 `last_seen` 停滞”的告警，告警应包含设备、时间窗和最后连接类型，不自动删除或重新注册 Peer。
- RDP 之外的 Redis、HTTP、SSH 等业务仍需分别做真实协议验证；一个 `nc` 成功不能代表所有大包和长连接都正常。
- 只有在 Relay-only 稳定验证完成后，才逐台评估恢复 P2P；不要为了低延迟一次性取消所有 Relay 保护。

## 6. 回滚

恢复 Windows RDP 默认传输策略：

```powershell
Remove-ItemProperty `
  -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services" `
  -Name SelectTransport -ErrorAction SilentlyContinue
Restart-Service TermService -Force
```

恢复 Windows Peer 的默认 ICE 选择：

```powershell
# 在管理员 PowerShell 中执行
& "$env:ProgramFiles\\NetBird\\netbird.exe" service reconfigure --service-env NB_FORCE_RELAY=false
```

恢复 macOS Windows App 默认 UDP 选择：

```bash
defaults delete com.microsoft.rdc.macos ClientSettings.EnableAvdUdpSideTransport
```

回滚后仍要重复“Peer 状态、真实 TCP、RDP 会话、目标事件”的完整验收，不以命令成功返回代替数据面验证。

## 7. 官方参考

- [NetBird 客户端环境变量](https://docs.netbird.io/client/environment-variables)
- [NetBird Relay 连接排障](https://docs.netbird.io/help/troubleshooting-relayed-connections)
- [Windows App macOS 已知问题](https://learn.microsoft.com/en-us/windows-app/troubleshoot-known-issues-limitations)
- [微软 RDP TCP-only 排障](https://learn.microsoft.com/en-us/azure/dev-box/how-to-resolve-dev-box-connectivity-issues)
- [NetBird RDS 间歇连接问题](https://github.com/netbirdio/netbird/issues/1653)
