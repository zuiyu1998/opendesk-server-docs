# 中继服务

中继服务 `opendesk relay` 在主机与客户端无法直连时转发**加密字节流**：主机主动建立反向隧道，
客户端按 ID 服务签发的票据连接，中继按 `session_id` 配对两条双工流。中继不解析 opendesk
消息，也看不到明文。

## 1. 监听与 ALPN

| 项目 | 值 |
| --- | --- |
| 进程 | `opendesk relay` |
| QUIC | UDP 47822（ALPN `opendesk-relay/1`） |
| TCP/TLS | 默认 47823，公网可配 443（同一 ALPN） |
| 证书 | 中继自签；主机/客户端不固定中继证书 |
| 认证 | ID 服务签发的 HMAC 票据（与 `relay.secret` 共享） |
| 会话 | 内存表 `session_id -> PendingHost`，QUIC/TCP 共用 |

中继证书不参与主机身份：配对后主机与客户端在字节流内再做一次 TLS 1.3（嵌套 TLS），
客户端仍按主机证书指纹 TOFU 校验。中继只看到外层 TLS 与嵌套 TLS 密文。

## 2. 总体流程

```mermaid
sequenceDiagram
    participant H as 主机
    participant ID as ID 服务
    participant R as 中继
    participant C as 客户端
    H->>ID: HostTicket
    ID-->>H: host ticket
    H->>R: AllocateHost{id, ticket}
    R-->>H: Allocated{session_id}
    H->>ID: SetRelaySession{session_id}
    C->>ID: LookupPunch / LookupRelay
    ID-->>C: relay ticket + session_id
    C->>R: ConnectClient{session_id, ticket}
    R-->>H: Paired
    R-->>C: Paired
    H-->>C: 嵌套 TLS + Welcome
    C->>H: Hello{token}
```

1. 主机向 ID 服务申请 host 票据；
2. 主机连中继 `AllocateHost`，中继生成 `session_id` 并保存等待流（120 s）；
3. 主机把 `session_id` 上报 ID 服务；
4. 客户端从 ID 服务拿到 client 票据与 `session_id`；
5. 客户端连中继 `ConnectClient`，中继配对并转发字节；
6. 配对后主机/客户端做嵌套 TLS，随后是现有 `Hello/Welcome` 会话。

## 3. 控制协议

消息为 `u32` 长度 + 1 字节类型 + 负载；前几条消息是控制，`Paired` 之后该流变为字节管道。

| 方向 | 类型 | 名称 | 字段 |
| --- | --- | --- | --- |
| 主机 → 中继 | 1 | `AllocateHost` | `id: string`、`ticket: string` |
| 客户端 → 中继 | 2 | `ConnectClient` | `session_id: u64`、`ticket: string` |
| 中继 → 主机 | 10 | `Allocated` | `session_id: u64` |
| 中继 → 两端 | 11 | `Paired` | 无 |
| 中继 → 端 | 12 | `Error` | `message: string` |

票据校验：HMAC-SHA256、角色（host/client）、`session_id`、有效期；`AllocateHost` 还必须校验
`ticket.id == id`。任一不匹配返回 `Error`。

## 4. 配对与转发

- 一个 `session_id` 只允许一个主机端 + 一个客户端；第二个客户端收到 `Error`/Busy。
- 主机等待超时 120 s；超时后移除等待流。
- 配对成功后中继只做双向字节拷贝，不解析长度前缀或 opendesk 消息。
- QUIC 与 TCP 共用同一张会话表，因此主机 QUIC + 客户端 TCP（或反向）也能配对。
- 流关闭/空闲即回收；`max_sessions` 限制并发会话数。

## 5. 嵌套 TLS

配对后的字节流上：

- 主机运行 rustls 服务端（现有 `cert.der`/`key.der`，ALPN `opendesk/1`，SNI `opendesk.local`）；
- 客户端运行 rustls 客户端，复用现有指纹校验，握手后与 `pins` 比对；
- 之后发送现有 `Hello/Welcome/Frame/Audio/Input`。

因此中继无法冒充主机；中继证书只用于外层传输，客户端不固定它。

## 6. 限速与指标

| 项目 | 说明 |
| --- | --- |
| `max_sessions` | 最大并发中继会话，默认 1024 |
| `max_bandwidth_mbps` | 每会话带宽上限（0 = 不限） |
| 打洞限速 | ID 服务侧每 ID 60 s 最多 6 次 |
| 指标 | `RelayHandle::metrics()`：active/total/bytes |
| 日志 | `中继会话已配对`、QUIC→TCP 回退、会话结束 |

带宽限制按每个方向统计；拷贝缓冲 32 KiB，超过预算时 sleep，不无限缓存。

## 7. 安全模型

| 威胁 | 防护 |
| --- | --- |
| 中继偷看/篡改 | 嵌套 TLS；中继只转发密文 |
| 中继冒充主机 | 客户端固定主机证书指纹；中继证书不参与主机身份 |
| 无票据/伪造/过期 | HMAC + 角色 + session + 有效期校验 |
| 开放中继滥用 | 必须持票据；会话/带宽上限 |
| 反射放大 | 不解析目标地址；打洞通知由 ID 服务限速 |
| 日志泄露 | 不记录令牌、票据、画面/音频内容 |

## 8. 配置与命令

```toml
[relay]
enabled = true
server = "relay.example.com:47822"
tcp_port = 443
max_bandwidth_mbps = 20
max_sessions = 1024
```

```bash
opendesk relay --bind 0.0.0.0 --port 47822 --tcp-port 443 \
  --max-bandwidth-mbps 20 --max-sessions 1024
```

- `relay.secret` 默认在数据目录；ID 服务必须使用同一个文件。
- `tcp_port = 443` 需要权限与防火墙放行；未放行时保留 47823。
- 测试：`cargo test --test relay_session`、`cargo test --test relay_tcp_session`。

## 9. 相关文档

- [ID 服务](id-service.md)
- [隧道与打洞](tunnel.md)
- [部署与验收](deployment.md)
- [服务器总览](README.md)
