# 服务化与会话（Phase A/B/C）

本文描述已实现的 **Windows 服务 + 用户/SYSTEM 会话 agent + 命名管道 IPC** 模型。
Phase A 解决“开机自启、UI 关闭后继续、agent 崩溃自动重启”；
Phase B 增加登录界面 SYSTEM agent、IPC 校验、优雅停止与本地 `SendSAS`；
Phase C 增加 **远程 SAS（Ctrl+Alt+End）** 与 **按目标用户 SID 收紧 IPC ACL**。

> 仍未完成：完整 Winlogon/UAC 安全桌面操作、多会话/会话选择、自动更新。

## 1. 组件

```text
opendesk-service（LocalSystem，SCM 服务）
├─ 会话监控：轮询活动控制台会话
├─ agent 拉起：WTSQueryUserToken + CreateProcessAsUserW
│  └─ 无用户令牌时：SYSTEM 主令牌 + SetTokenInformation(TokenSessionId)
├─ 心跳看护：命名管道读取 PING，发送 STOP
└─ 日志：%ProgramData%\opendesk\logs

opendesk agent（用户会话，用户或 SYSTEM 权限）
├─ 运行现有 host（捕获/编码/音频/输入/QUIC/ID/中继）
├─ 连接服务命名管道，每 5 s 发送心跳，接收 STOP
└─ 用户 agent：%APPDATA%\opendesk；SYSTEM agent：%ProgramData%\opendesk

opendesk UI（可选，当前不强制）
└─ 仍可独立运行 GUI；Phase A/B 不通过 IPC 控制 UI
```

服务只负责生命周期，不直接捕获桌面；捕获/注入/音频/网络都在目标会话 agent 中，符合
“服务不碰交互桌面”的 Windows Session 0 隔离要求。

## 2. 数据目录

| 目录 | 用途 | 权限 |
| --- | --- | --- |
| `%ProgramData%\opendesk` | 服务日志；SYSTEM agent 数据目录；用户 profile 解析失败回退 | SYSTEM |
| `%APPDATA%\opendesk` | 用户 agent 的 `config.toml`、`token`、`id`、证书、日志 | 当前用户 |

服务通过 `GetUserProfileDirectoryW` 从用户令牌解析 profile，再拼
`AppData\Roaming\opendesk`；普通用户 agent 不需要管理员预先给 ProgramData 授权。
登录界面没有用户令牌时使用 SYSTEM 令牌 + ProgramData 数据目录。

首次启动 agent 时会生成默认 `config.toml`、`token`、`id`、自签证书；要启用 ID/中继，
编辑用户 `%APPDATA%\opendesk\config.toml` 后重启服务。

## 3. 安装与运行

需要管理员权限：

```powershell
opendesk service install
opendesk service start
opendesk service status
opendesk service sas       # 本地触发 Ctrl+Alt+Del（需策略允许）
opendesk service stop
opendesk service uninstall
```

`install` 注册的服务：

```text
名称: opendesk-service
显示名: opendesk service
启动: 自动
账户: LocalSystem
命令行: "<exe>" service run
```

服务启动后每 2 s 检查活动控制台会话；会话变化或 agent 退出/无心跳时，终止旧 agent 并在
当前会话拉起新 agent。

## 4. IPC 心跳

- 每次拉起 agent 生成随机管道名：`\\.\pipe\opendesk-service-<16 hex>`；
- 服务用 SDDL `D:(A;;GA;;;SY)(A;;GA;;;BA)(A;;GA;;;<目标用户 SID>)` 创建管道；
  SYSTEM agent 的目标 SID 为 SYSTEM；SID 查询失败时才回退到交互用户；
- agent 连接后发送 `READY\n`，随后每 5 s 发送 `PING\n`；
- 服务校验客户端：
  - `GetNamedPipeClientProcessId` 取 PID；
  - `ProcessIdToSessionId` 必须等于目标会话；
  - `QueryFullProcessImageNameW` 必须等于当前 `opendesk.exe`；
- 服务 15 s 内没有数据，或 agent 进程退出，则重启 agent；
- 服务停止或会话切换时先发送 `STOP\n`，agent 优雅停止 host；最多等 6 s，再强制终止；
- 管道名通过 agent 命令行传入。

**远程 SAS**：远程客户端按 `Ctrl+Alt+End` 时，主机不注入本地 End，而是通过 agent 管道发送
`SAS\n`；服务收到后调用 `SendSAS`，等价 Ctrl+Alt+Del。仍受系统策略与安全桌面权限限制。

## 5. 会话与生命周期

| 场景 | Phase A/B/C 行为 |
| --- | --- |
| 开机未登录 | 无用户令牌，使用 SYSTEM 令牌在活动会话拉起 agent（登录界面） |
| 用户登录 | 检测到用户令牌，切换为普通用户 agent（使用用户数据目录） |
| 用户锁屏 | agent 继续运行；安全桌面操作仍需 Phase C 完善 |
| 用户注销 | 用户 agent 退出；服务切回 SYSTEM agent/等待登录 |
| 快速切换用户 | 跟踪活动控制台会话，切换后重启 agent |
| UI 关闭 | 服务与 agent 不受影响 |
| agent 崩溃/无心跳 | 服务 2 s 轮询发现后重启 |
| 服务停止 | 发送 STOP，agent 优雅停止 host；超时后强制终止 |
| 更新 | 需停止服务/替换 exe/重启；自动更新未实现 |

`opendesk service sas` 可在服务进程本地调用 `SendSAS`；远程客户端按 **Ctrl+Alt+End** 通过
agent 管道触发同一路径。

## 6. 限制

- **登录界面/UAC 仍不完整**：已能在无用户令牌时用 SYSTEM agent 进入活动会话，但 Winlogon/
  UAC 安全桌面的捕获/注入尚未完整验证；远程 `Ctrl+Alt+End` 是否能穿透 UAC 取决于安全桌面
  权限与系统策略。
- **单会话**：只跟踪活动控制台会话；不支持多会话并发/会话选择。
- **无 UI IPC**：服务不提供状态查询给 GUI；用 `opendesk service status`。
- **管道 ACL 已按用户 SID**：SDDL 允许 SYSTEM/Administrators/目标用户；仍建议后续加进程
  签名与消息认证。
- **自动更新未实现**：需停服务、替换 exe、重启。
- **未做真实系统服务安装验证**：代码已实现，安装/启动需要管理员权限；当前开发环境未执行
  `service install`（避免修改系统服务）。

## 7. 验收清单（Phase A/B/C）

- [ ] 管理员执行 `service install`，`sc query opendesk-service` 显示存在；
- [ ] `service start` 后服务状态 Running；
- [ ] 当前用户会话出现 `opendesk.exe agent --pipe ...` 进程；
- [ ] 登录界面/无用户时出现 SYSTEM agent 进程（需实机验证）；
- [ ] agent 日志显示 host 启动；服务日志显示“已在用户会话启动 agent”；
- [ ] 结束 agent 进程，2–5 s 内自动重启；
- [ ] `service stop` 后 agent 在 6 s 内优雅退出；
- [ ] `service sas` 能触发 Ctrl+Alt+Del（系统策略允许时）；
- [ ] 远程客户端按 `Ctrl+Alt+End`，服务日志出现 SAS 请求并触发安全桌面（实机验证）；
- [ ] 非法进程连接命名管道被用户 SID/会话/路径校验拒绝；
- [ ] `service uninstall` 删除服务；
- [ ] 用户 `%APPDATA%\opendesk` 下生成 config/token/id/证书。

## 8. 剩余（Phase D）

- Winlogon/UAC 安全桌面完整支持与实机验证；
- 多会话、会话选择与隐私策略；
- 自动更新；
- IPC 进程签名/消息认证；
- 网络进服务/共享内存送帧（可选架构演进）。

## 9. 相关文档

- [服务器总览](README.md)
- [部署与验收](deployment.md)
- [架构](../architecture.md)
