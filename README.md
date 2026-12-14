# 服务器功能总览

> `docs/server/` 汇总服务器侧功能：**ID 服务协议、中继服务、NAT 打洞/隧道**。
> 每个功能独立成文，本页只做索引、角色说明与总体架构。
>
> **注意：本项目已移除本地 `opendesk id-server` 实现。** [id-service.md](id-service.md) 与
> [api.md](api.md) 仍作为协议/外部实现参考；按 ID/中继模式需自行部署兼容 ID 服务。

## 功能划分

| 文档 | 负责的功能 | 主要内容 |
| --- | --- | --- |
| [id-service.md](id-service.md) | ID 服务 | 地址解析、租约/secret、中继票据、打洞信令（Control/Punch） |
| [relay-service.md](relay-service.md) | 中继服务 | QUIC/TCP 监听、`AllocateHost`/`ConnectClient` 配对、嵌套 TLS、票据、限速/指标 |
| [tunnel.md](tunnel.md) | 隧道与 NAT 打洞 | 候选地址、打洞流程、直连优先、自动中继回退、路径显示 |
| [deployment.md](deployment.md) | 部署与验收 | TOML/CLI、端口、`relay.secret`、IPv6/TCP 443、安全、测试与长稳 |
| [service.md](service.md) | 服务化与会话（Phase A/B/C） | Windows 服务 + 用户/SYSTEM agent + IPC 校验/远程 SAS/优雅停止 |
| [api.md](api.md) | 实现 API（语言无关） | 线格式、消息表、状态机、跨语言实现指南、测试向量 |
| [api-rust.md](api-rust.md) | Rust 参考实现 | 当前 Rust 代码的公开函数/类型映射（非规范） |

## 角色

| 角色 | 说明 |
| --- | --- |
| ID 服务 | 会合/信令：注册、查询、租约、中继票据、打洞通知（**外部实现**；本项目不再内置） |
| 中继服务 | 字节流中继：配对主机反向隧道与客户端连接，不解析内容 |
| 主机 | 被控端；同时接受直连、维护 ID 控制连接、按需建立中继反向隧道 |
| 客户端 | 控制端；按「直连/打洞 → 中继」顺序建立会话 |

## 总体架构

```mermaid
flowchart LR
    subgraph H["主机（NAT 后）"]
        HM["媒体 QUIC 端点<br/>UDP 47820"]
        HC["ID 控制连接"]
        HR["中继反向隧道"]
    end
    subgraph ID["ID 服务"]
        IS["注册/查询/租约"]
        IT["中继票据"]
        IP["打洞通知"]
    end
    subgraph R["中继服务"]
        RQ["QUIC 47822"]
        RT["TCP/TLS 47823 或 443"]
        RP["会话配对 / 字节转发"]
    end
    subgraph C["客户端（NAT 后）"]
        CM["媒体 QUIC 端点"]
        CC["连接策略"]
    end
    HM <-->|直连 / 打洞 QUIC| CM
    HC <-->|opendesk-id/1| IS
    CC <-->|opendesk-id/1| IS
    HC -.PunchNotify.-> IP
    HR <-->|opendesk-relay/1| RQ
    CC <-->|opendesk-relay/1| RQ
    CC <-->|TCP/TLS 回退| RT
    RQ --- RP
    RT --- RP
```

## 连接路径

1. **直连**：客户端与主机直接 QUIC/TLS 会话（局域网或地址可达）。
2. **打洞**：ID 服务交换观察地址，主机发探测、客户端同时发 Initial，尽量建立直连。
3. **中继（QUIC）**：主机主动连中继形成反向隧道，客户端连同一中继，按会话配对。
4. **中继（TCP/TLS）**：QUIC 中继失败时自动回退 TCP（默认 47823，公网可配 443）。

无论直连还是中继，媒体消息（`Hello/Welcome/Frame/Audio/Input`）与协议 v5 保持不变；
中继路径在字节流内再做一次 TLS，主机证书指纹 TOFU 仍由客户端校验。

## 阶段状态

| 阶段 | 内容 | 状态 |
| --- | --- | --- |
| Phase 0 | `SessionIo` 传输抽象，直连行为不变 | 已完成 |
| Phase 1 | 中继服务、主机反向隧道、嵌套 TLS、HMAC 票据 | 已完成 |
| Phase 2 | ID 控制连接、打洞信令、自动直连/中继回退、F3 路径 | 已完成 |
| Phase 3 | TCP/TLS 回退、IPv6、打洞限速、带宽上限、中继指标 | 主要项已完成 |

未实现：多中继/就近选择。

## 验收摘要

- 33 单元 + 7 集成测试通过（`m2_session` 直连 QUIC 回环）。
- 30 分钟直连压测：1800 s / 36000 帧（20.0 fps）、0 断线，RSS 漂移 0.0% / 0.2%。
- 发布版 TCP 回退冒烟：5.1 s / 100 帧（19.8 fps），主机 `path="relay-tcp"`。

详细命令、端口、安全与验收标准见 [deployment.md](deployment.md)。
