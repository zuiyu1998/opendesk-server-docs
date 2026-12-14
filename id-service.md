# ID 服务协议

> **本项目已移除本地 `opendesk id-server` 实现。** 本文描述 `opendesk-id/1` 协议，供外部
> 兼容实现或自行部署参考；本项目仅保留主机注册、客户端查询/控制/票据获取代码。
> 纯 `ip:port` 直连不需要 ID 服务；按 ID、打洞、中继模式才需要。

ID 服务是 opendesk 的**会合/信令服务**：把 6–12 位数字 ID 解析成主机地址，签发中继票据，
并在打洞时向主机推送客户端观察地址。它不参与主机身份认证，也不转发画面/音频。

## 1. 端点与定位

| 项目 | 值 |
| --- | --- |
| 进程 | 外部兼容实现（本仓库不再提供 `opendesk id-server`） |
| 传输 | QUIC + TLS 1.3 |
| ALPN | `opendesk-id/1` |
| 默认端口 | UDP 47821 |
| 证书 | 自签；客户端**不固定** ID 服务证书 |
| 数据 | 内存表 + 数据目录下 `relay.secret`（仅中继票据） |

> ID 服务证书不做固定：它只承担地址解析/信令；连接主机的安全仍由主机证书指纹 TOFU 保证。
> 恶意 ID 服务可以误导地址或拒绝服务，但无法解密会话。

## 2. 消息格式

每条消息是 `u32` 小端长度 + 1 字节类型 + 负载；普通请求每条 QUIC 双向流一次请求一次响应，
`Control` 是持久连接。长度上限与媒体消息一致（4 MiB）。

## 3. 基础协议

### 3.1 请求

| 类型 | 名称 | 字段 |
| --- | --- | --- |
| 1 | `Register` | `id: string`、`port: u16`、`secret: string` |
| 2 | `Lookup` | `id: string` |

### 3.2 响应

| 类型 | 名称 | 字段 |
| --- | --- | --- |
| 1 | `Ok` | 注册成功 |
| 2 | `Found` | `addr: string`（`ip:port`，IPv6 为 `[addr]:port`） |
| 3 | `NotFound` | ID 未注册/租约过期 |
| 4 | `Conflict` | ID 格式非法、端口为 0、secret 不匹配 |

### 3.3 租约与 secret

- 主机启动后立即注册，之后每 **10 s** 续约，租约 **45 s**；停止后到期自动失效。
- 注册 IP 取 ID 服务看到的对端 IP（不信任请求体），端口取主机上报的监听端口。
- 同一 ID 在租约内只允许首次注册的 secret；不同 secret 返回 `Conflict`，防止抢注。
- 租约过期后允许新 secret 接管；过期条目的 `relay_session`/`public_addr` 不得带入新注册。
- 客户端把纯数字目标视为 ID；TOFU 固定键为 `id:<ID>`，主机换 IP 后指纹仍能对上。

## 4. 中继票据与会话

ID 服务与中继共享 `relay.secret`（64 位十六进制），票据使用 HMAC-SHA256：

```text
payload = version:u8, id:string, role:u8, has_session:bool, [session_id:u64],
          expires_unix:u64, nonce:u64
ticket  = payload || HMAC-SHA256(relay_secret, payload)   // 以 payload_hex.tag_hex 传输
```

| 类型 | 名称 | 字段 |
| --- | --- | --- |
| 3 | `SetRelaySession` | `id: string`、`secret: string`、`session_id: u64` |
| 4 | `HostTicket` | `id: string`、`secret: string` |
| 5 | `LookupRelay` | `id: string` |

| 类型 | 名称 | 字段 |
| --- | --- | --- |
| 5 | `HostTicket` | `ticket: string` |
| 6 | `FoundRelay` | `addr`、`relay_addr`、`relay_tcp_addr`、`session_id`、`ticket` |

- 主机票据：300 s 有效，角色 host，用于 `AllocateHost`；
- 客户端票据：60 s 有效，角色 client，绑定 `session_id`，用于 `ConnectClient`；
- 主机上报的 `relay_session` 在续约时保留；中继会话 ID 变化时重新上报。

## 5. 打洞信令

### 5.1 主机控制连接

| 类型 | 名称 | 字段 |
| --- | --- | --- |
| 6 | `Control` | `id: string`、`secret: string`、`port: u16` |
| 7 | `ControlOk` | `public_addr: string`（媒体端点经 NAT 的观察地址） |
| 11 | `PunchNotify` | `client_addr: string`（客户端观察地址） |

主机从**媒体 QUIC 端点**连接 ID 服务，因此 `ControlOk.public_addr` 就是媒体流量的公网映射；
ID 服务保存该 ID 的控制消息通道，用于推送打洞通知。同一 ID 只保留最新 `Control` 连接
（用唯一 `epoch` 标识）；旧连接退出时只有 epoch 仍匹配才允许删除通道，避免误删新连接。

### 5.2 客户端查询与打洞

| 类型 | 名称 | 字段 |
| --- | --- | --- |
| 7 | `LookupPunch` | `id: string` |
| 8 | `Punch` | `id: string` |

| 类型 | 名称 | 字段 |
| --- | --- | --- |
| 8 | `FoundPunch` | `candidates: [string]`、`relay_addr`、`relay_tcp_addr`、`session_id`、`ticket` |
| 9 | `PunchAccepted` | 已向主机推送通知 |
| 10 | `PunchUnavailable` | 主机控制连接不在线或已被限速 |

- `candidates` = 控制观察到的公网地址 + 主机上报的 `ip:port`（去重）；
- 打洞请求限速：同一 ID 在 60 s 内最多 6 次；
- `LookupPunch` 同时返回中继票据，打洞失败可直接走中继。

### 5.3 时序

```mermaid
sequenceDiagram
    participant H as 主机
    participant ID as ID 服务
    participant C as 客户端
    H->>ID: Register + Control（媒体端点）
    ID-->>H: ControlOk{public_addr}
    C->>ID: LookupPunch{id}
    ID-->>C: FoundPunch{candidates, relay ticket}
    C->>ID: Punch{id}
    ID->>H: PunchNotify{client_addr}
    H->>C: QUIC 探测（打开 NAT）
    C->>H: QUIC Initial（媒体）
    H-->>C: TLS + Welcome
```

## 6. 安全边界

- ID 服务可看到 ID、注册 IP、端口、中继会话与打洞元数据；不应记录令牌/票据/媒体内容。
- ID 服务被攻破时可误导地址或拒绝服务，但客户端仍会校验主机证书指纹，无法解密。
- 票据只授予连接中继的权限，不授予会话认证；主机令牌与 TOFU 仍独立生效。
- 部署时 `relay.secret` 必须与中继一致，权限建议仅服务账号可读。

## 7. 配置与命令

```toml
[id]
enabled = true
server = "id.example.com:47821"

[relay]
enabled = true
server = "relay.example.com:47822"
tcp_port = 443
```

```bash
# 由外部兼容实现提供，启动命令取决于该实现
# 本项目不再提供 `opendesk id-server`
```

- 外部实现需支持等价的 `--relay` 中继票据签发；TCP 地址按 `[relay].tcp_port` 推导。
- 需支持关闭票据/中继信息（客户端只能直连）的部署模式。
- 测试：`cargo test --lib ids`（客户端协议/校验）。

## 8. 相关文档

- [中继服务](relay-service.md)
- [隧道与打洞](tunnel.md)
- [部署与验收](deployment.md)
- [服务器总览](README.md)
