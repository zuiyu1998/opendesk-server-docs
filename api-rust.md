# Rust 参考实现映射（可选）

> 这是当前 opendesk Rust 代码的公开接口映射，**不是线协议规范**。
> 其他语言实现只需遵循 [api.md](api.md) 的字节格式与状态机；本页仅用于对照/嵌入测试。

## 1. ID 服务（`src/ids.rs`）

```rust
pub const ids::ALPN: &[u8] = b"opendesk-id/1";
pub const ids::DEFAULT_PORT: u16 = 47821;

pub struct IdRelay {
    pub addr: String,      // QUIC 中继
    pub tcp_addr: String,  // TCP/TLS 中继
    pub secret: String,    // 与中继共享
}

pub fn ids::start_server(
    store: &Store,
    bind: &str,
    port: u16,
    stop: Arc<AtomicBool>,
    relay: Option<IdRelay>,
) -> Result<IdServer>;

pub fn ids::run_server(bind: String, port: u16, relay: Option<IdRelay>) -> Result<()>;

impl IdServer {
    pub local_addr: SocketAddr;
    pub fn stop(&self);
    pub fn join(self) -> Result<()>;
}

pub fn ids::spawn_registrar(
    server: String,
    id: String,
    secret: String,
    port: u16,
    stop: Arc<AtomicBool>,
    notify: Option<Box<dyn Fn(RegisterStatus) + Send>>,
) -> thread::JoinHandle<()>;

pub enum RegisterStatus { Registered, Failed(String) }
```

辅助查询/控制：

```rust
pub fn ids::lookup(server: &str, id: &str) -> Result<Option<String>>;
pub async fn ids::lookup_async(server: &str, id: &str) -> Result<Option<String>>;

pub struct RelayEndpoint {
    pub addr: String,
    pub relay_addr: String,
    pub relay_tcp_addr: String,
    pub session_id: u64,
    pub ticket: String,
}
pub fn ids::lookup_relay(server: &str, id: &str) -> Result<Option<RelayEndpoint>>;
pub async fn ids::lookup_relay_async(server: &str, id: &str) -> Result<Option<RelayEndpoint>>;

pub fn ids::host_ticket(server: &str, id: &str, secret: &str) -> Result<String>;
pub async fn ids::host_ticket_async(server: &str, id: &str, secret: &str) -> Result<String>;
pub fn ids::set_relay_session(server: &str, id: &str, secret: &str, session_id: u64) -> Result<()>;
pub async fn ids::set_relay_session_async(
    server: &str, id: &str, secret: &str, session_id: u64,
) -> Result<()>;

pub struct PunchInfo { pub candidates: Vec<String>, pub relay: Option<RelayEndpoint> }
pub async fn ids::lookup_punch(
    endpoint: &quinn::Endpoint, server: &str, id: &str,
) -> Result<Option<PunchInfo>>;
pub async fn ids::request_punch(
    endpoint: &quinn::Endpoint, server: &str, id: &str,
) -> Result<bool>;

pub struct ControlLink {
    pub public_addr: SocketAddr,
    pub send: quinn::SendStream,
    pub recv: quinn::RecvStream,
}
pub async fn ids::open_control(
    endpoint: &quinn::Endpoint, server: &str, id: &str, secret: &str, port: u16,
) -> Result<ControlLink>;
pub async fn ids::renew_control(
    link: &mut ControlLink, id: &str, secret: &str, port: u16,
) -> Result<()>;
pub async fn ids::read_punch(link: &mut ControlLink) -> Result<SocketAddr>;
```

## 2. 中继服务（`src/relay.rs`）

```rust
pub const relay::ALPN: &[u8] = b"opendesk-relay/1";

pub fn relay::start(
    store: &Store,
    bind: &str,
    port: u16,
    tcp_port: u16,
    secret: String,
    max_sessions: usize,
    max_bandwidth_mbps: u32,
    stop: Arc<AtomicBool>,
) -> Result<RelayHandle>;

pub fn relay::run(
    bind: String,
    port: u16,
    tcp_port: u16,
    secret: String,
    max_sessions: usize,
    max_bandwidth_mbps: u32,
) -> Result<()>;

pub struct RelayHandle {
    pub local_addr: SocketAddr,
    pub tcp_addr: SocketAddr,
}
impl RelayHandle {
    pub fn stop(&self);
    pub fn metrics(&self) -> RelayMetrics;
    pub fn join(self) -> Result<()>;
}

pub struct RelayMetrics {
    pub active_sessions: u32,
    pub total_sessions: u64,
    pub bytes_forwarded: u64,
}

pub fn relay::tcp_addr_for(server: &str, tcp_port: u16) -> String;
pub fn relay::encode_allocate_host(id: &str, ticket: &str) -> Vec<u8>;
pub fn relay::encode_connect_client(session_id: u64, ticket: &str) -> Vec<u8>;
pub fn relay::decode_allocated(data: &[u8]) -> Result<u64>;
pub fn relay::decode_paired(data: &[u8]) -> Result<()>;
```

## 3. 票据（`src/ticket.rs`）

```rust
pub const ticket::ROLE_HOST: u8 = 1;
pub const ticket::ROLE_CLIENT: u8 = 2;

pub struct ticket::Ticket {
    pub id: String,
    pub role: u8,
    pub session_id: Option<u64>,
    pub expires_unix: u64,
    pub nonce: u64,
}
impl Ticket {
    pub fn new(id: &str, role: u8, session_id: Option<u64>, ttl_secs: u64) -> Self;
    pub fn encode(&self) -> Vec<u8>;
    pub fn decode(data: &[u8]) -> Result<Self>;
    pub fn sign(&self, secret_hex: &str) -> Result<String>;
    pub fn verify(
        token: &str, secret_hex: &str,
        expected_role: u8, expected_session: Option<u64>,
    ) -> Result<Self>;
}
```

## 4. 传输/会话（`src/session.rs`）

```rust
pub trait AsyncReadWrite: AsyncRead + AsyncWrite + Send + Unpin {}
pub type Duplex = Box<dyn AsyncReadWrite>;

pub struct SessionIo {
    pub reader: Box<dyn AsyncRead + Send + Unpin>,
    pub writer: Box<dyn AsyncWrite + Send + Unpin>,
}
impl SessionIo {
    pub fn from_quic(send: SendStream, recv: RecvStream) -> Self;
    pub fn from_duplex<T: AsyncReadWrite + 'static>(stream: T) -> Self;
    pub fn from_server_tls<T: AsyncReadWrite + 'static>(tls: TlsStream<T>) -> Self;
    pub fn from_client_tls<T: AsyncReadWrite + 'static>(tls: TlsStream<T>) -> Self;
    pub async fn shutdown(&mut self) -> Result<()>;
}
```

- 直连：QUIC 双工流 → `SessionIo::from_quic`。
- 中继：QUIC/TCP → 外层 TLS → `Duplex`；配对后嵌套 TLS → `SessionIo::from_server_tls` /
  `from_client_tls`。

## 5. 配置结构（`src/config.rs`）

```rust
pub struct RelaySection {
    pub enabled: bool,
    pub server: String,
    pub bind: String,
    pub port: u16,
    pub tcp_port: u16,
    pub max_bandwidth_mbps: u32,
    pub max_sessions: u32,
}

pub struct ConnectionSection {
    pub prefer_direct: bool,
    pub direct_timeout_ms: u64,
    pub relay_timeout_ms: u64,
}
```

## 6. 测试入口

```bash
cargo test --lib                 # 单元（票据/消息/IPv6/限速）
cargo test --test punch_session  # 打洞信令 + 自动直连
cargo test --test relay_session  # QUIC 中继
cargo test --test relay_tcp_session # TCP/TLS 回退
```

## 7. 相关文档

- [语言无关 API 规范](api.md)
- [服务器总览](README.md)
- [部署与验收](deployment.md)
