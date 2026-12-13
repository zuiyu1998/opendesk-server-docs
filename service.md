# 服务化与会话（Phase A）

本文描述已实现的 **Windows 服务 + 用户会话 agent + 命名管道心跳** 模型。目标是先解决
“开机自启、UI 关闭后继续、agent 崩溃自动重启”，暂不覆盖登录界面/UAC/多会话。

## 1. 组件

```text
opendesk-service（LocalSystem，SCM 服务）
├─ 会话监控：轮询活动控制台会话
├─ agent 拉起：WTSQueryUserToken + CreateProcessAsUserW
├─ 心跳看护：命名管道读取 PING
└─ 日志：%ProgramData%\opendesk\logs

opendesk agent（用户会话，用户权限）
├─ 运行现有 host（捕获/编码/音频/输入/QUIC/ID/中继）
├─ 连接服务命名管道，每 5 s 发送心跳
└─ 日志/数据：%APPDATA%\opendesk

opendesk UI（可选，当前不强制）
└─ 仍可独立运行 GUI；Phase A 不通过 IPC 控制 UI
```

服务只负责生命周期，不直接捕获桌面；捕获/注入/音频/网络都在用户会话 agent 中，符合
“服务不碰交互桌面”的 Windows Session 0 隔离要求。

## 2. 数据目录

| 目录 | 用途 | 权限 |
| --- | --- | --- |
| `%ProgramData%\opendesk` | 服务日志；用户 profile 解析失败时的回退目录 | SYSTEM 创建 |
| `%APPDATA%\opendesk` | agent 的 `config.toml`、`token`、`id`、证书、日志 | 当前用户 |

agent 通过 `GetUserProfileDirectoryW` 从用户令牌解析 profile，再拼
`AppData\Roaming\opendesk`，因此不需要管理员预先给 ProgramData 授权。

首次启动 agent 时会生成默认 `config.toml`、`token`、`id`、自签证书；要启用 ID/中继，
编辑用户 `%APPDATA%\opendesk\config.toml` 后重启服务。

## 3. 安装与运行

需要管理员权限：

```powershell
opendesk service install
opendesk service start
opendesk service status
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
- 服务创建管道并等待连接；
- agent 连接后发送 `READY\n`，随后每 5 s 发送 `PING\n`；
- 服务 15 s 内没有收到数据，或 agent 进程退出，则终止并重启 agent；
- 管道名通过 agent 命令行传入。

Phase A 未给管道设置自定义 ACL，依赖随机管道名；Phase B 应改为：
- 显式安全描述符（仅 SYSTEM/Administrators/当前用户）；
- 校验客户端 PID/SID/进程签名；
- 命令白名单与消息认证。

## 5. 会话与生命周期

| 场景 | Phase A 行为 |
| --- | --- |
| 开机未登录 | 无用户令牌，不启动 agent；登录后启动 |
| 用户锁屏 | agent 继续运行（是否能操作安全桌面取决于桌面权限，Phase B 完善） |
| 用户注销 | agent 退出；服务等待下一次登录 |
| 快速切换用户 | 服务只跟踪活动控制台会话，切换后重启 agent |
| UI 关闭 | 服务与 agent 不受影响（若使用服务模式） |
| agent 崩溃/无心跳 | 服务 2 s 轮询发现后重启 |
| 服务停止 | 终止 agent；host 随之停止 |
| 更新 | 需停止服务/替换 exe/重启；自动更新未实现 |

## 6. 限制

- **无登录界面/UAC**：Phase B 才处理 Winlogon/UAC 安全桌面；当前只能控制已登录桌面。
- **单会话**：只跟踪活动控制台会话；不支持多会话并发/会话选择。
- **无 UI IPC**：服务不提供状态查询给 GUI；用 `opendesk service status`。
- **无优雅停止**：服务用 `TerminateProcess` 结束 agent；Phase B 可加 IPC STOP。
- **管道 ACL 未收紧**：Phase A 用随机名；生产部署前应加 ACL/进程校验。
- **未做真实系统服务安装验证**：代码已实现，安装/启动需要管理员权限；当前开发环境未执行
  `service install`（避免修改系统服务）。

## 7. 验收清单（Phase A）

- [ ] 管理员执行 `service install`，`sc query opendesk-service` 显示存在；
- [ ] `service start` 后服务状态 Running；
- [ ] 当前用户会话出现 `opendesk.exe agent --pipe ...` 进程；
- [ ] agent 日志显示 host 启动；服务日志显示“已在用户会话启动 agent”；
- [ ] 结束 agent 进程，2–5 s 内自动重启；
- [ ] `service stop` 后 agent 退出；
- [ ] `service uninstall` 删除服务；
- [ ] 用户 `%APPDATA%\opendesk` 下生成 config/token/id/证书。

## 8. 后续（Phase B/C）

- Phase B：登录界面/UAC、`SendSAS`、IPC ACL/进程校验、优雅停止、自动更新。
- Phase C：网络进服务、多会话、共享内存送帧、会话选择与隐私策略。

## 9. 相关文档

- [服务器总览](README.md)
- [部署与验收](deployment.md)
- [架构](../architecture.md)
