# 部署与验收

本文覆盖服务器功能的配置、CLI、端口、部署拓扑、安全边界与验收。协议细节分别见
[ID 服务](id-service.md)、[中继服务](relay-service.md) 与 [隧道](tunnel.md)。

## 1. 配置

```toml
[id]
enabled = true
server = "id.example.com:47821"

[relay]
enabled = true
server = "relay.example.com:47822"
# TCP/TLS 回退端口（公网可部署 443）
tcp_port = 443
# 每会话带宽上限（Mbps，0 = 不限）
max_bandwidth_mbps = 0
# 最大并发中继会话
max_sessions = 1024

[connection]
# 直连/打洞优先，超时或失败自动走中继
prefer_direct = true
direct_timeout_ms = 1500
relay_timeout_ms = 3000
```

旧版 `config.toml` 缺少 `[audio]` / `[id]` / `[relay]` / `[connection]` 时，
启动会自动补齐默认段并保留原内容。

## 2. CLI

| 进程 | 参数 | 说明 |
| --- | --- | --- |
| `opendesk id-server` | `--bind`、`--port`、`--relay ADDR`、`--no-relay` | 地址解析 + 中继票据；secret 取数据目录 |
| `opendesk relay` | `--bind`、`--port`、`--tcp-port`、`--max-sessions`、`--max-bandwidth-mbps` | QUIC 47822 + TCP 47823（可配 443） |
| `opendesk host` | `--relay ADDR`、`--relay-tcp ADDR`、`--no-relay` | 建立中继反向隧道 |
| `opendesk connect` | `--relay`、`--no-direct`、`--direct`、`--no-relay` | 默认直连优先/失败中继 |
| `opendesk service` | `install`、`uninstall`、`start`、`stop`、`status`、`sas` | Windows 服务化（Phase A/B） |
| `opendesk agent` | `--pipe NAME`、`--data-dir DIR` | 服务在用户会话拉起的 agent |

常用：

```bash
# 机器 A（公网/可达）：中继 + ID 服务，二者共用 relay.secret
opendesk relay --bind 0.0.0.0 --port 47822 --tcp-port 443 --max-bandwidth-mbps 20
opendesk id-server --bind 0.0.0.0 --port 47821 --relay <A>:47822

# 主机（NAT 后）
opendesk host --id 123456789 --id-server <A>:47821 \
  --relay <A>:47822 --relay-tcp <A>:443 --token <TOKEN>

# 客户端：默认直连/打洞优先
opendesk connect 123456789 --id-server <A>:47821 --token <TOKEN>

# 强制中继 / 跳过直连
opendesk connect 123456789 --id-server <A>:47821 --token <TOKEN> --relay
opendesk connect 123456789 --id-server <A>:47821 --token <TOKEN> --no-direct
```

## 3. 端口

| 端口 | 协议 | 用途 |
| --- | --- | --- |
| 47820/udp | QUIC `opendesk/1`、`opendesk-punch/1` | 媒体直连/打洞 |
| 47821/udp | QUIC `opendesk-id/1` | ID 服务 |
| 47822/udp | QUIC `opendesk-relay/1` | 中继（QUIC） |
| 47823/tcp（可配 443） | TLS `opendesk-relay/1` | 中继（TCP/TLS 回退） |

公网部署至少放行：ID 47821/UDP、中继 47822/UDP 与 443/TCP（或 47823/TCP）。
若只放行 TCP，直连/QUIC 中继不可用，但 TCP/TLS 中继仍可工作。

## 4. relay.secret

- ID 服务与中继共享 `relay.secret`（64 位十六进制，数据目录下）。
- 同机部署：使用同一 `OPENDESK_HOME` 即可。
- 跨机部署：把 `relay.secret` 复制到两边相同路径，权限设为仅服务账号可读。
- 轮换 secret 会使未过期票据失效；需同时更新 ID 服务与中继并重启。

## 5. IPv6 与 TCP 443

- 监听地址支持 IPv6 字面量：`--bind ::`；ID 候选自动格式化为 `[addr]:port`。
- `tcp_port = 443` 需要相应权限与防火墙放行；否则保留默认 47823 并显式放行。
- 客户端/主机解析候选时同时支持 IPv4/IPv6。

## 6. 安全边界

| 威胁 | 防护 |
| --- | --- |
| 中继偷看/篡改 | 嵌套 TLS；中继只转发密文 |
| 中继冒充主机 | 客户端固定主机证书指纹（TOFU）；中继证书不参与身份 |
| ID 服务被攻破 | 可误导/拒绝服务，但无法解密；客户端仍校验主机指纹 |
| 票据伪造/重放 | HMAC-SHA256、短有效期、角色 + session 绑定 |
| 开放中继滥用 | 必须持票据；会话/带宽上限 |
| 打洞反射放大 | 每 ID 60 s 最多 6 次；探测无状态、不转发任意目标 |
| 日志泄露 | 不记录令牌、票据、画面/音频内容 |

**信任边界**：ID 服务与中继由部署者运维；客户端只信任固定过的主机证书指纹。
中继能看到通信元数据（IP、时长、流量），但看不到内容。

## 7. 可观测性

- 日志：`path="direct"|"relay"|"relay-tcp"`、`session_id`、`peer`、中继地址；
  回退时记录 QUIC→TCP。
- 客户端 F3 显示 `path: direct|relay`；无头压测输出 `路径 direct/relay`。
- 中继 `RelayHandle::metrics()`：active/total/bytes。
- 当前未接入 Prometheus 等外部指标系统；可从中继日志或嵌入代码读取 metrics。

## 8. 测试与验收

### 8.1 自动化

```bash
cargo test --all-targets                 # 38 单元 + 10 集成
cargo test --test punch_session          # 打洞信令 + 自动直连
cargo test --test relay_session          # QUIC 中继 + 反向隧道
cargo test --test relay_tcp_session      # TCP/TLS 回退
```

### 8.2 验收标准

| 编号 | 场景 | 预期 |
| --- | --- | --- |
| AC-19 | ID + 主机（不启用中继），客户端默认连接 | `path="direct"`，F3 `path: direct` |
| AC-20 | 主机启用中继，客户端默认/`--no-direct` | 自动走中继，`path="relay"`，画面/输入正常 |
| AC-21 | 中继抓包 | 只能看到 TLS 密文 |
| AC-22 | 中继路径下 Busy/令牌错误/指纹变化 | 与直连行为一致 |
| AC-23 | 断线重连 | 优先上次路径，失败回退另一条 |
| AC-24 | 30 min 直连压测 | 0 断线；RSS 漂移 <10% |
| AC-25 | QUIC 中继 | 画面/输入正常，日志 `path="relay"` |
| AC-26 | 票据伪造/过期/角色不匹配 | 中继拒绝 |
| AC-27 | QUIC 中继地址不可达、TCP 可用 | 自动回退，`path="relay-tcp"` |
| AC-28 | 主机 `--bind ::` | IPv6 监听/候选格式正确，会话正常 |

### 8.3 30 min 长稳结果（2026-12-13）

- 1800 s / 36000 帧（20.0 fps）、音频 50 包/秒、0 断线；
- 主机 RSS 前/后段中位数 29.6/29.6 MB（0.0%），客户端 20.5/20.5 MB（0.2%）；
- 路径为直连；中继/TCP 回退做过短时冒烟。

## 9. 风险与后续

1. **对称 NAT/CGNAT**：打洞可能失败，靠中继兜底；真实成功率需现场矩阵。
2. **UDP 完全封锁**：TCP/TLS 中继可回退，但直连仍只走 QUIC。
3. **中继成本**：带宽/并发是主要成本；使用 `max_bandwidth_mbps` / `max_sessions` 限制。
4. **票据密钥分发**：`relay.secret` 需安全复制/轮换。
5. **中继路径限速**：主机看到的对端是 relay，按 IP 的认证限速效果有限；按 ID/token 的补充限速待做。
6. **多中继/就近选择**：未实现，当前单中继地址。
7. **隐私模式**：隐藏直连候选/强制中继尚未实现。
8. **合规**：自建中继涉及公网带宽与日志留存，部署者需明确责任边界。

## 10. 相关文档

- [服务器总览](README.md)
- [ID 服务](id-service.md)
- [中继服务](relay-service.md)
- [隧道与打洞](tunnel.md)
