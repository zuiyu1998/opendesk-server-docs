# 隧道与 NAT 打洞

隧道解决的是「两端怎么找到彼此、穿过 NAT/防火墙、直连失败怎么办」；它不改变媒体协议。
opendesk 的策略是：**直连/打洞优先，失败自动走中继**。

## 1. 问题与目标

大多数主机在 NAT/CGNAT 后，没有公网入站端口；企业网络还可能拦截 UDP。目标是：

- 能直连时走直连，延迟最低；
- 双方都在 NAT 后时尝试打洞；
- 打洞失败自动中继，不要求用户手动切换；
- 中继路径仍端到端加密（嵌套 TLS）；
- 无法使用 UDP 时回退 TCP/TLS 中继。

## 2. 端点复用与公网映射

主机/客户端尽量用**同一个媒体 QUIC 端点**（UDP 47820）做：

- 直连/打洞；
- 连接 ID 服务（`Control`/`LookupPunch`）；
- 连接中继（QUIC）。

这样 ID 服务观察到的源地址就是媒体流量的 NAT 映射（要求 endpoint-independent mapping；
对称 NAT 下可能不一致，打洞失败后走中继）。

主机注册仍由 registrar 续约；`ControlOk.public_addr` 取自媒体端点上的控制连接，
因此打洞候选与媒体流量一致。

## 3. 候选地址

ID 服务返回的 `candidates`：

1. `Control` 观察到的公网地址（`public_addr`）；
2. 主机上报的 `ip:port`；
3. 去重；IPv6 格式为 `[addr]:port`。

客户端按候选顺序/预算尝试；当前实现以总预算 `direct_timeout_ms` 控制。

## 4. 打洞流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant ID as ID 服务
    participant H as 主机
    C->>ID: LookupPunch{id}
    ID-->>C: FoundPunch{candidates, relay ticket}
    C->>ID: Punch{id}
    ID->>H: PunchNotify{client_addr}
    H->>C: QUIC 探测（ALPN opendesk-punch/1，打开主机 NAT）
    C->>H: QUIC Initial（ALPN opendesk/1，发往候选）
    H-->>C: QUIC 握手 + TLS
    C->>H: Hello{token}
    H-->>C: Welcome
```

- 主机收到 `PunchNotify` 后用媒体端点向客户端观察地址发一次 **一次性 QUIC 连接**
  （ALPN `opendesk-punch/1`），只为打开本端 NAT；客户端不配置该 ALPN，连接会被丢弃。
- 客户端同时向候选发送正常媒体 Initial（QUIC 自带重传）。
- 打洞成功后完成 `Hello/Welcome` 与令牌认证；客户端没有申请中继会话，无需取消。
- 若 `PunchUnavailable`（主机控制掉线/限速），客户端仍可尝试盲发候选，失败后走中继。

## 5. 客户端连接策略

```mermaid
stateDiagram-v2
    [*] --> Lookup
    Lookup --> DirectAttempt: FoundPunch
    DirectAttempt --> Connected: 直连/打洞成功
    DirectAttempt --> RelayConnect: 超过 direct_timeout_ms 或候选失败
    RelayConnect --> Connected: 中继配对 + 嵌套 TLS
    RelayConnect --> DirectAttempt: 中继失败且未强制
    Connected --> [*]
```

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `prefer_direct` | true | 关闭后跳过直连，直接中继 |
| `direct_timeout_ms` | 1500 | 直连/打洞总预算 |
| `relay_timeout_ms` | 3000 | 中继连接预算 |
| `--relay` | false | 强制中继 |
| `--no-direct` | false | 跳过直连/打洞 |
| `--direct` | true | 恢复直连优先 |
| 重连路径 | 上次成功路径 | 客户端用 `AtomicU8` 记录，失败后回退另一条 |

- 直连成功：`path="direct"`；中继成功：`path="relay"`。
- 中继先尝试 QUIC；失败后自动 TCP/TLS（`relay_tcp_addr`）。
- 中继失败且未强制时，重连可回退直连（`prefer_relay` 分支）。

## 6. 主机侧集成

- **ID 控制任务**：媒体端点连 ID 服务，保持 `Control` 连接，接收 `PunchNotify`；
  断线每 2 s 重连。租约由 registrar 续约，控制连接只负责打洞通知。
- **打洞探测**：`opendesk-punch/1` 一次性 QUIC 连接，300 ms 后取消。
- **中继任务**：申请票据 → `AllocateHost` → 上报 `session_id` → 等待 `Paired` →
  嵌套 TLS 服务端 → 统一 `serve_session`。
- 直连与中继竞争同一个 `ActiveSession`；后到者收到 `Busy`。

## 7. 传输抽象

`src/session.rs` 的 `SessionIo` 只暴露读端/写端：

```rust
pub struct SessionIo {
    pub reader: Box<dyn AsyncRead + Send + Unpin>,
    pub writer: Box<dyn AsyncWrite + Send + Unpin>,
}
```

- 直连：`from_quic`（QUIC 双工流）；
- 中继：`from_server_tls` / `from_client_tls`（配对流上完成嵌套 TLS 后拆分）；
- `session::Duplex` 统一 QUIC/TCP 双工流，中继控制与转发共用。

## 8. 失败矩阵

| 情况 | 结果 |
| --- | --- |
| 同一局域网/可达地址 | 直连，无中继流量 |
| 双方普通家用 NAT | 打洞成功，直连 |
| 一方对称 NAT / CGNAT | 打洞失败，自动切中继 |
| UDP 被拦截 | 中继回退 TCP/TLS（默认 47823，可配 443） |
| 中继 QUIC 不可用 | 自动 TCP/TLS |
| ID 服务不可用 | 直连仍可用；新中继无法取票 |
| 主机控制连接掉线 | 无法主动打洞；客户端盲发失败后中继 |

## 9. 测试

- `tests/punch_session.rs`：ID 控制 + LookupPunch/Punch + 自动直连。
- `cargo test --test relay_session` / `--test relay_tcp_session`：中继路径。
- 手工 NAT 矩阵（家用 NAT/对称 NAT/CGNAT/UDP 封锁）需在真实部署环境执行。
- 30 min 直连长稳压测已通过；中继/TCP 回退做过短时冒烟。

## 10. 相关文档

- [ID 服务](id-service.md)
- [中继服务](relay-service.md)
- [部署与验收](deployment.md)
- [服务器总览](README.md)
