# 服务器 API 参考（语言无关）

> 本文是 **ID 服务与中继服务的实现规范**，面向任意后端语言（Go/Java/C#/Node/Python/Rust 等）。
> 规范以**线协议与状态机**为准；Rust 只是当前参考实现，见 [api-rust.md](api-rust.md)。
>
> 这里的 API 不是 HTTP/REST：ID 服务与中继都使用自定义二进制长度前缀协议，
> 运行在 QUIC（或 TCP/TLS 回退）之上。

## 1. 术语与约定

| 术语 | 说明 |
| --- | --- |
| ID 服务 | 会合/信令：注册、查询、租约、中继票据、打洞通知 |
| 中继 | 字节流转发：配对主机反向隧道与客户端连接 |
| 主机 | 被控端；向 ID 注册、建立中继反向隧道 |
| 客户端 | 控制端；查询 ID、尝试直连/打洞、失败走中继 |
| `session_id` | 中继分配的会话标识（非 0 `u64`） |
| 票据 | ID 服务用 `relay.secret` 签发的 HMAC 凭据 |

规范用语：**必须/MUST**、**应当/SHOULD**、**可以/MAY**。

## 2. 线格式

### 2.1 帧

所有消息使用同一种帧：

```text
+----------------+----------+-------------------+
| length: u32 LE | type: u8 | payload: bytes    |
+----------------+----------+-------------------+
```

- `length` = 其后的字节数（`1 + payload.len()`），不包含 `length` 字段本身。
- 最大帧 4 MiB；超过或 `length == 0` 必须拒绝。
- 所有整数小端；无填充、无对齐。
- 一条 QUIC 双向流（或 TCP/TLS 流）上连续发送多条帧；接收方按长度精确读取。

### 2.2 基本类型

| 类型 | 编码 |
| --- | --- |
| `u8/u16/u32/u64` | 固定宽度小端 |
| `bool` | `u8`：0=false，1=true |
| `string` | `u16` 长度 + UTF-8 字节；长度超限拒绝 |
| `[string]` | `u16` 数量 + 逐个 `string` |
| `Option<u64>` | `u8` 存在位 + 存在时 `u64` |

字段长度上限（规范值；超过即协议错误）：

| 字段 | 上限 |
| --- | --- |
| ID | 64 字节 |
| 地址（`addr`/`relay_addr`/`relay_tcp_addr`/candidate） | 128 字节 |
| secret | 256 字节 |
| ticket | 4096 字节 |
| 中继 `Error.message` | 512 字节 |

### 2.3 传输

| 服务 | 传输 | ALPN | 默认端口 |
| --- | --- | --- | --- |
| ID 服务 | QUIC + TLS 1.3 | `opendesk-id/1` | UDP 47821 |
| 中继（QUIC） | QUIC + TLS 1.3 | `opendesk-relay/1` | UDP 47822 |
| 中继（TCP 回退） | TCP + TLS 1.3 | `opendesk-relay/1` | TCP 47823（可配 443） |

- **TLS profile**：TLS 1.3；SNI/证书 SAN 建议 `opendesk.local`；自签证书即可。
  ID 服务/中继的证书客户端**不固定**，但必须完成 TLS 握手。
- **QUIC profile**：支持 QUIC v1 + 双向流 + ALPN；建议 keepalive 5 s、idle timeout 15 s；
  不使用 0-RTT/QUIC datagram。连接关闭码不承载业务语义。
- **流用法**：ID 普通请求每条双向流一次请求/响应；`Control` 复用一条持久双向流；
  中继每条连接一条双向流（QUIC）或一条 TLS 流（TCP）。
- 中继控制消息与用户字节共用同一条流：`Paired` 之后变为原始字节管道。

### 2.4 协议错误

以下情况应视为**协议错误并关闭连接**，不要尝试重新同步：

- `length == 0`、`length > 4 MiB` 或流在帧中途 EOF；
- 未知 `type`；
- 字符串长度越界、UTF-8 非法、列表数量越界；
- `bool` 不是 0/1；
- 中继在 `Paired` 之后仍收到控制帧（实现应已进入字节管道）。
- ID 服务没有通用 `Error` 响应；语义错误用 `NotFound`/`Conflict` 表达，畸形帧直接断开。
- 中继在控制阶段可用 `Error{message}` 表达语义错误；发送后关闭该流。

## 3. 常量与限制

| 项目 | 值 |
| --- | --- |
| 媒体协议版本 | 5（不影响 ID/中继线协议） |
| ID 租约 | 45 s；续约间隔 10 s |
| 打洞限速 | 每 ID 60 s 内最多 6 次 |
| 中继等待客户端 | 120 s |
| 中继默认并发 | 1024 |
| 每会话带宽 | `max_bandwidth_mbps`，0=不限 |
| 票据 TTL | host 300 s；client 60 s |
| 转发缓冲 | 32 KiB/方向（参考值） |

## 4. ID 服务 API

### 4.1 请求（主机/客户端 → ID 服务）

字段顺序即编码顺序。

| 类型 | 名称 | 字段 |
| --- | --- | --- |
| 1 | `Register` | `id:string`、`port:u16`、`secret:string` |
| 2 | `Lookup` | `id:string` |
| 3 | `SetRelaySession` | `id:string`、`secret:string`、`session_id:u64` |
| 4 | `HostTicket` | `id:string`、`secret:string` |
| 5 | `LookupRelay` | `id:string` |
| 6 | `Control` | `id:string`、`secret:string`、`port:u16` |
| 7 | `LookupPunch` | `id:string` |
| 8 | `Punch` | `id:string` |

### 4.2 响应（ID 服务 → 主机/客户端）

| 类型 | 名称 | 字段 |
| --- | --- | --- |
| 1 | `Ok` | 无 |
| 2 | `Found` | `addr:string` |
| 3 | `NotFound` | 无 |
| 4 | `Conflict` | 无 |
| 5 | `HostTicket` | `ticket:string` |
| 6 | `FoundRelay` | `addr:string`、`relay_addr:string`、`relay_tcp_addr:string`、`session_id:u64`、`ticket:string` |
| 7 | `ControlOk` | `public_addr:string` |
| 8 | `FoundPunch` | `candidates:[string]`、`relay_addr:string`、`relay_tcp_addr:string`、`session_id:u64`、`ticket:string` |
| 9 | `PunchAccepted` | 无 |
| 10 | `PunchUnavailable` | 无 |
| 11 | `PunchNotify` | `client_addr:string` |

`PunchNotify` 只出现在持久 `Control` 连接上，不是普通请求的响应。

### 4.3 状态模型

按 ID 维护：

```text
Entry {
  ip, port, secret, seen,
  relay_session: optional u64,
  public_addr: optional address
}
```

不变量：

- `now - seen < 45 s` 才有效；主机每 10 s `Register` 续约。
- 同一 ID 租约内只接受首次 secret；不同 secret → `Conflict`。
- **租约过期**：`Lookup` 返回 `NotFound`；`Control`/`SetRelaySession`/`HostTicket` 视为未注册
  或 secret 不匹配；过期条目的 `relay_session`/`public_addr` **不得**带入新注册。
- **续约**：同一 secret 且租约有效时，`Register` 保留 `relay_session` 与 `public_addr`。
- `Control` 的 `public_addr` 取该连接的对端地址，不信任请求体。
- **控制代际**：每个 `Control` 连接有唯一 `epoch`；ID 表只保留最新 `(epoch, channel)`。
  新连接替换旧连接；旧连接退出时只有 `epoch` 仍匹配才允许删除。`PunchNotify` 只发给最新连接。
- `LookupPunch.candidates` = `public_addr` + `format(ip, port)`，去重；IPv6 用 `[addr]:port`。
- `Punch` 每 ID 60 s 最多 6 次，超出 → `PunchUnavailable`。
- `SetRelaySession` 需要匹配 secret 且在租约内。

### 4.4 请求处理伪代码

```text
handle_register(req):
  if !valid_id(req.id) or req.port == 0: return Conflict
  e = table.get(req.id)
  if e.valid() and e.secret != req.secret: return Conflict
  carry = e.valid() and e.secret == req.secret
  table.put(req.id, {
    ip: peer_ip, port: req.port, secret: req.secret, seen: now,
    relay_session: carry ? e.relay_session : none,
    public_addr:   carry ? e.public_addr   : none,
  })
  return Ok

handle_lookup(id):
  e = table.get(id)
  if e.valid(): return Found(format_addr(e.ip, e.port))
  return NotFound

handle_control(id, secret, port):
  e = table.get(id)
  if e == none: return NotFound
  if e.secret != secret: return Conflict
  e.public_addr = peer_addr; e.port = port; e.seen = now
  epoch = random_u64()
  controls[id] = (epoch, new_channel())
  send ControlOk(format_addr(peer_addr))
  loop:
    msg = channel.recv() or incoming Control(renew)
    if msg: send msg
    if renew: e.seen = now; e.public_addr = peer_addr
  if controls[id].epoch == epoch: controls.remove(id)

handle_lookup_punch(id):
  e = table.get(id)
  if !e.valid(): return NotFound
  candidates = dedup([e.public_addr, format_addr(e.ip, e.port)])
  relay = if e.relay_session: sign_client_ticket(id, e.relay_session)
  return FoundPunch(candidates, relay)

handle_punch(id):
  if !rate_limit(id): return PunchUnavailable
  ch = controls.get(id)
  if ch == none: return PunchUnavailable
  ch.send(PunchNotify(format_addr(peer_addr)))
  return PunchAccepted
```

### 4.5 票据格式

```text
payload:
  version:u8 = 1
  id:string
  role:u8            // host=1, client=2
  has_session:u8     // 0/1
  [session_id:u64]   // has_session=1 时存在
  expires_unix:u64
  nonce:u64

ticket = hex(payload) + "." + hex(HMAC-SHA256(relay_secret, payload))
```

- `relay_secret` 是 64 位十六进制（32 字节）；HMAC 对整个 payload 计算。
- 签名使用小写十六进制；校验必须常量时间比较。
- host 票据：300 s、无 session；client 票据：60 s、必须绑定 `session_id`。
- 中继校验：签名、角色、session、`now <= expires_unix`；`nonce` 供审计/后续防重放。

## 5. 中继 API

### 5.1 控制消息

| 方向 | 类型 | 名称 | 字段 |
| --- | --- | --- | --- |
| 主机 → 中继 | 1 | `AllocateHost` | `id:string`、`ticket:string` |
| 客户端 → 中继 | 2 | `ConnectClient` | `session_id:u64`、`ticket:string` |
| 中继 → 主机 | 10 | `Allocated` | `session_id:u64` |
| 中继 → 两端 | 11 | `Paired` | 无 |
| 中继 → 端 | 12 | `Error` | `message:string` |

控制消息同样使用第 2 节的帧。`Paired` 之后该流不再包含控制帧，直接转发字节。

> **MUST**：`AllocateHost` 必须校验 `ticket.id == id`，并校验票据角色为 host。
> 否则持有自己 host 票据的主机可以为任意 ID 分配中继会话（跨 ID 占用/DoS）。

### 5.2 状态机

```text
on AllocateHost(id, ticket):
  t = verify(ticket, role=host, secret)
  if t.id != id: Error("invalid ticket id")
  lock(sessions):
    if count >= max_sessions: unlock; Error("中继会话已满")
    sid = random_nonzero_u64_unique_locked()
    sessions[sid] = {id, stream, created=now}
  unlock
  send Allocated(sid)
  after 120s: lock; if sessions[sid] still exists: remove/close

on ConnectClient(sid, ticket):
  verify(ticket, role=client, session=sid, secret)
  lock(sessions):
    p = sessions.remove(sid)
  if p == none: Error("中继会话不存在或已过期")
  if now - p.created > 120s: Error("中继会话已过期")
  send Paired to client
  send Paired to host
  (host_r, host_w) = split(p.stream)
  (client_r, client_w) = split(client_stream)
  copy(host_r -> client_w)   // 单方向 EOF 后 shutdown(client_w)
  copy(client_r -> host_w)   // 另一方向继续，直到 EOF/超时
  active++; total++; bytes += copied
```

不变量：

- **票据绑定**：`AllocateHost` 的 `ticket.id` 必须等于请求 `id`；client 票据由 session 绑定。
- **容量原子性**：`max_sessions` 检查、`session_id` 生成与插入必须在同一临界区完成，
  否则并发 `AllocateHost` 可能超出上限或产生重复 ID。
- **配对原子性**：`ConnectClient` 的 `remove` 必须原子；并发连接只有一个成功，其他返回 `Error`。
- **重复分配**：同一主机重复 `AllocateHost` 会创建新会话，旧等待会话直到 120 s 超时才回收；
  当前协议没有幂等键，客户端应只使用最新的 `session_id`。
- 一个 `session_id` 只配对一个主机 + 一个客户端。
- QUIC 与 TCP 共用同一张会话表（允许跨传输配对）。
- 中继不解析嵌套 TLS 或 opendesk 媒体消息。
- **半关闭**：单方向 EOF 后关闭对应写端，另一方向继续；会话在双向结束/超时后清理。
- **背压**：拷贝使用有界缓冲（参考 32 KiB）并等待写端可写，不无限缓存。
- 每会话带宽限制按单方向计算；0 表示不限。
- `active` 在双向拷贝结束后递减；`total/bytes` 累计。

### 5.3 错误消息

`Error.message` 是 UTF-8 字符串，建议使用稳定语义（具体文案可本地化）：

| 场景 | 建议语义 |
| --- | --- |
| 票据无效/过期/角色或 session 不匹配 | `invalid ticket` |
| 会话数达到上限 | `relay full` |
| 会话不存在/已过期 | `unknown or expired session` |
| 主机等待超时 | `session expired` |

客户端收到 `Error` 后应重新向 ID 服务取票；不要重试同一张失效票据。

## 6. 跨语言实现指南

### 6.1 必需能力

- QUIC v1 + TLS 1.3 + ALPN + 双向流；或 TCP + TLS 1.3 + ALPN（回退）。
- HMAC-SHA256、十六进制编解码、常量时间比较。
- CSPRNG 生成非 0 `u64` 会话 ID。
- 单调时钟用于超时；Unix 秒用于票据过期。
- 有界队列/背压；不要无限缓存待发送数据。

### 6.2 ID 服务实现步骤

1. 加载/生成自签证书，启动 QUIC 端点，ALPN `opendesk-id/1`。
2. 实现帧编解码与请求/响应类型表；每条普通请求用一条双向流。
3. 维护 `id -> Entry` 表；处理 `Register`/`Lookup`/`SetRelaySession`/`HostTicket`/`LookupRelay`。
4. `Control` 使用持久双向流：写 `ControlOk`，之后可并发写 `PunchNotify`、读续约。
5. 实现 `LookupPunch` 候选与 `Punch` 限速/推送。
6. 用共享 `relay.secret` 签发 HMAC 票据；实现过期/角色/session 校验所需字段。
7. 优雅停止：关闭监听/端点，等待处理任务退出。

### 6.3 中继实现步骤

1. 启动 QUIC 端点（ALPN `opendesk-relay/1`）与 TCP/TLS 监听（同 ALPN）。
2. 每条连接接受一条双向流/一条 TLS 流，先读取控制帧。
3. `AllocateHost`：校验票据 → 生成唯一 `session_id` → `Allocated` → 存等待表。
4. `ConnectClient`：校验票据 → 取等待流 → 双方 `Paired` → 拆分并双向拷贝。
5. 实现 120 s 超时、最大会话数、每会话带宽、统计指标。
6. 关闭连接时清理等待表/统计；避免复制任务泄漏。

### 6.4 并发与流读取

- **不要把读取 future 放进会取消的 `select`**：长度前缀读到一半被取消会破坏流状态。
  用专用读循环/任务，或使用不会取消的读取封装。
- 每条流同一时间只允许一个写者；多生产者用队列串行化。
- ID 服务的 `Control` 需要同时读续约、写通知；读/写在不同方向，可并发。
- 中继配对后只做字节拷贝，但两个方向要独立任务/协程，避免互相阻塞。

### 6.5 IPv6 与地址

- 监听地址支持 IPv6 字面量（如 `::`）。
- 对外地址格式：IPv4 `a.b.c.d:port`；IPv6 `[addr]:port`。
- 候选去重时按字符串或规范化地址比较。

### 6.6 安全

- ID/中继证书自签是预期行为；客户端不固定它们，但必须完成 TLS。
- 中继看不到媒体明文：嵌套 TLS 由主机/客户端完成，中继不得尝试终止它。
- 票据只授予中继连接权限；主机令牌与证书 TOFU 仍独立校验。
- 日志不记录令牌、票据、画面/音频内容。
- `relay.secret` 仅服务账号可读；轮换会使未过期票据失效。

## 7. 配置与 CLI 契约

配置键（TOML）：

```toml
[id]
enabled = true
server = "id.example.com:47821"

[relay]
enabled = true
server = "relay.example.com:47822"
tcp_port = 443
max_bandwidth_mbps = 0
max_sessions = 1024

[connection]
prefer_direct = true
direct_timeout_ms = 1500
relay_timeout_ms = 3000
```

`relay.secret`：

- 64 位十六进制，默认数据目录下 `relay.secret`。
- ID 服务与中继必须共享同一值；跨机部署复制文件。

CLI（参考命名，可由其他语言实现等价命令）：

```text
id-server --bind ADDR --port N --relay ADDR --no-relay  # 外部兼容实现，不属于本仓库
relay     --bind ADDR --port N --tcp-port N --max-sessions N --max-bandwidth-mbps N
```

## 8. 错误与重试

| 场景 | 响应/错误 | 调用方 |
| --- | --- | --- |
| ID 未注册/租约过期 | `NotFound` | 致命/重新注册 |
| secret 不匹配 | `Conflict` | 致命 |
| 未启用中继 | `Conflict` | 回退直连 |
| 控制连接不在线 | `PunchUnavailable` | 盲发/中继 |
| 票据无效/过期 | 中继 `Error` | 重新取票 |
| 中继已满 | 中继 `Error` | 退避/回退 |
| 会话不存在/过期 | 中继 `Error` | 重新查询/取票 |
| 网络超时 | 传输层错误 | 指数退避重试 |

## 9. 线格式测试向量

### 9.1 `Lookup`（id=`123456789`）

```text
payload = 02 0900 313233343536373839
frame   = 0c000000 020900313233343536373839
```

### 9.2 `Found`（addr=`127.0.0.1:47820`）

```text
payload = 02 0f00 3132372e302e302e313a3437383230
frame   = 12000000 020f003132372e302e302e313a3437383230
```

### 9.3 票据（固定测试值）

- key = 32 个字节 `0x11`（十六进制 `1111...11`，共 64 个字符）
- id = `123456789`
- role = host (`1`)，无 session
- expires_unix = `2000000000`
- nonce = `0x1112131415161718`

```text
payload = 010900313233343536373839010000943577000000001817161514131211
tag     = 84f6e652e741958ac802ad45c9fd35e39a898160d8235220e44a0639ee35edbc
ticket  = 010900313233343536373839010000943577000000001817161514131211.84f6e652e741958ac802ad45c9fd35e39a898160d8235220e44a0639ee35edbc
```

> 该票据的 `expires_unix` 是 2033 年，仅用于编码/HMAC 互操作测试；正式实现应使用当前时间。

### 9.4 ID 消息 payload 向量

固定值：`id=123456789`、`port=47820`、`secret=00×32`（64 个 `0`）、
`addr=127.0.0.1:47820`、`relay=203.0.113.1:47822`、`tcp=203.0.113.1:443`、
`session=42`、`ticket=aa.bb`。帧 = `u32le(payload 长度) || payload`。

| 方向 | 消息 | payload（hex） |
| --- | --- | --- |
| 请求 | Register | `010900313233343536373839ccba400030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030` |
| 请求 | Lookup | `020900313233343536373839` |
| 请求 | SetRelaySession | `0309003132333435363738394000303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030302a00000000000000` |
| 请求 | HostTicket | `040900313233343536373839400030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030` |
| 请求 | LookupRelay | `050900313233343536373839` |
| 请求 | Control | `060900313233343536373839400030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030303030ccba` |
| 请求 | LookupPunch | `070900313233343536373839` |
| 请求 | Punch | `080900313233343536373839` |
| 响应 | Ok | `01` |
| 响应 | Found | `020f003132372e302e302e313a3437383230` |
| 响应 | NotFound | `03` |
| 响应 | Conflict | `04` |
| 响应 | HostTicket | `05050061612e6262` |
| 响应 | FoundRelay | `060f003132372e302e302e313a343738323011003230332e302e3131332e313a34373832320f003230332e302e3131332e313a3434332a00000000000000050061612e6262` |
| 响应 | ControlOk | `070f003132372e302e302e313a3437383230` |
| 响应 | FoundPunch | `0802000f003132372e302e302e313a34373832300e0031302e302e302e323a343738323011003230332e302e3131332e313a34373832320f003230332e302e3131332e313a3434332a00000000000000050061612e6262` |
| 响应 | PunchAccepted | `09` |
| 响应 | PunchUnavailable | `0a` |
| 响应 | PunchNotify | `0b12003139382e35312e3130302e373a3530303030` |

### 9.5 中继消息 payload 向量

| 方向 | 消息 | payload（hex） |
| --- | --- | --- |
| 请求 | AllocateHost | `010900313233343536373839050061612e6262` |
| 请求 | ConnectClient | `022a00000000000000050061612e6262` |
| 响应 | Allocated | `0a2a00000000000000` |
| 响应 | Paired | `0b` |
| 响应 | Error("relay full") | `0c0a0072656c61792066756c6c` |

### 9.6 畸形输入

| 输入 | 期望 |
| --- | --- |
| `length=0` | 协议错误，关闭连接 |
| `length=0x00400001`（4 MiB+1） | 协议错误，关闭连接 |
| payload 只有 `length` 没有 `type` | 协议错误，关闭连接 |
| 未知 `type=0xFF` | 协议错误，关闭连接 |
| string 长度大于剩余字节 | 协议错误，关闭连接 |
| UTF-8 非法 | 协议错误，关闭连接 |
| `bool` 值不是 0/1 | 协议错误，关闭连接 |
| 中继已 `Paired` 后收到控制帧 | 不会发生；实现必须直接转发字节 |

### 9.7 互操作检查

- 用同一向量在目标语言编码，逐字节比较。
- HMAC 结果必须一致；校验时使用常量时间比较。
- 用实际 QUIC/TCP 连接跑 `Lookup`/`Register`/`AllocateHost`/`ConnectClient` 回环。
- 至少覆盖：正常路径、未知 ID、secret 冲突、票据 ID 不匹配、票据过期、
  中继已满、重复 `ConnectClient`、TCP 回退、IPv6 地址。

## 10. 持久化与重启

- ID 表的 `Entry`、控制通道、中继会话表、打洞限速计数均在内存；进程重启后丢失。
- `relay.secret` 与 TLS 证书应持久化；重启后 ID 服务与中继必须继续使用同一 secret。
- ID 服务重启：主机 registrar 会重新 `Register`，`Control` 会重连并重新分配 `public_addr`；
  旧 `relay_session` 不应被视为有效，主机应重新 `AllocateHost` 并 `SetRelaySession`。
- 中继重启：所有 `session_id` 失效；客户端应重新 `LookupPunch`/取票，不能复用旧 ticket。
- 不要在重启后复用旧会话 ID；会话表为空时 `ConnectClient` 返回 `Error`。

## 11. 兼容与版本

- 媒体协议 v5 不变；ID/中继扩展通过新增消息类型实现。
- ID ALPN 当前 `opendesk-id/1`、中继 `opendesk-relay/1`；不兼容变更应升级 ALPN 并保留旧版降级。
- 票据版本字段当前为 1；变更 payload 需提升版本并同步 ID/中继。
- `relay.secret` 轮换会使未过期票据失效，必须同时更新两端。

## 12. 相关文档

- [Rust 参考实现映射（可选）](api-rust.md)
- [服务器总览](README.md)
- [ID 服务](id-service.md)
- [中继服务](relay-service.md)
- [隧道与打洞](tunnel.md)
- [部署与验收](deployment.md)
