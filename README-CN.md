# Cursor BYOK Revived

[English](README.md) · [下载](https://github.com/ewbang/cursor-byok-revived/releases/latest) · [反馈问题](https://github.com/ewbang/cursor-byok-revived/issues)

在 Cursor 的模型列表中选择自己的模型，继续使用 Agent 对话和工具调用。桌面应用在本机运行网关，把选中模型的请求转发给你配置的服务商。

**v1.0.2 修复了 Cursor 3.36.4 无法开始对话的问题。** 如果模型测试通过，但发送消息时出现 `BidiAppend data_binary` 和 HTTP 400，请升级网关。这个版本能读取 Cursor 发送的二进制和十六进制两种消息。

## 下载 Windows x64 版

| [v1.0.2 发布包](https://github.com/ewbang/cursor-byok-revived/releases/tag/v1.0.2) | 使用方式 |
| --- | --- |
| [安装版 EXE](https://github.com/ewbang/cursor-byok-revived/releases/download/v1.0.2/Cursor-BYOK_1.0.2_x64-setup.exe) | 运行安装向导，适合日常使用 |
| [便携版 ZIP](https://github.com/ewbang/cursor-byok-revived/releases/download/v1.0.2/cursor-byok-1.0.2-windows-amd64.zip) | 解压到固定目录，运行 `cursor-byok-desktop.exe` |
| [SHA-256 校验值](https://github.com/ewbang/cursor-byok-revived/releases/download/v1.0.2/SHA256SUMS.txt) | 用 PowerShell 的 `Get-FileHash` 核对下载文件 |

升级前请先从系统托盘退出旧版。安装版和便携版二选一。此版本提供 Tauri 更新签名，安装程序未使用 Windows Authenticode 证书签名。

## 发起第一次对话

1. 启动网关，进入 **模型配置 → Cursor**。如果你已经为 Cursor 设置了代理，请先记下原配置。
2. 点击 **初始化 CA**，按提示在系统中信任本机证书。网关会配置 Cursor 的本地代理，用该证书解析经过代理的 HTTPS 请求。
3. 点击 **添加模型**。根据服务商文档选择协议，填写服务地址、API Key 和模型 ID。显示名称可以自定义，模型 ID 必须与服务商一致。
4. 点击 **保存并测试**。看到模型返回内容后，保持网关运行，完全退出并重新打开 Cursor。
5. 新建对话，在模型列表里手动选择刚添加的模型，发送一条简短消息。打开网关的 **调用详细**，核对模型和返回结果。

![Cursor BYOK 的模型配置界面](images/en-model-1.png)

### 选择请求协议

按服务商提供的接口路径选择协议。同一个模型有时会支持多个接口。

| 接口路径示例 | 对应协议 |
| --- | --- |
| `/v1/chat/completions` | OpenAI Chat Completions |
| `/v1/responses` | OpenAI Responses |
| `/v1/messages` | Anthropic Messages |

> 使用自定义模型时，消息、相关代码上下文和工具结果可能发送到所选服务商，并按其规则计费。请只连接可信服务。网关还会在本机保存配置和调用记录，分享日志前请移除密钥、私人对话和代码。

## 排查问题

| 现象 | 优先检查 |
| --- | --- |
| 测试返回 401 或 403 | 检查 API Key、服务地址和该密钥的模型权限 |
| 测试通过，Cursor 里看不到模型 | 确认本地 CA 已受信任，代理已启用。完全退出 Cursor 后重开并新建对话 |
| 对话没有出现在调用记录里 | 检查是否选中了自定义模型。`Auto` 使用 Cursor 官方服务 |
| 升级后仍报 `data_binary` 错误 | 从托盘退出旧进程，确认启动的是本仓库的 v1.0.2 或更新版本 |
| 对话正常，Tab 补全异常 | 在 **系统设置 → TAB 设置** 单独检查补全服务 |

[提交问题](https://github.com/ewbang/cursor-byok-revived/issues)时，请附上操作系统、Cursor 和网关版本、请求协议、测试结果及脱敏后的错误信息。Windows 网关日志位于 `%USERPROFILE%\.cursor-byok-v3\logs`。

## 从源码运行

准备 Rust 稳定版、Node.js 22、npm 和 [Tauri 2 系统依赖](https://v2.tauri.app/start/prerequisites/)。在仓库根目录执行以下命令。

```sh
npm --prefix apps/desktop ci
npm --prefix apps/desktop run tauri:dev
```

在另一个终端检查前端和对话链路。

```sh
npm --prefix apps/desktop run check
cargo test --locked -p cursor-server --test connect_wire --test interrupt
```

### 请求如何流转

```text
Cursor → 本地代理 → 协议解码 → 会话调度 → Agent 循环 ⇄ 模型服务商
                                           ├─ 工具结果 → 继续当前循环
                                           ├─ 消息与调用记录 → SQLite
                                           └─ 流式响应 → Cursor
```

```text
apps/desktop/       # 桌面应用
├── src/            # React 配置界面与调用记录
└── src-tauri/      # 窗口、托盘、内嵌服务和更新
server/src/         # 网关运行时
├── local_app/      # Cursor 代理和证书配置
├── api/            # Cursor 请求和 /byok/v1 接口
├── cursor/         # 会话、上下文与工具调度
├── run/            # 模型调用循环和中断处理
├── provider/       # 上游协议适配
└── store/          # SQLite 持久化
protocols/cursor/   # Protobuf 消息定义
server/tests/       # 协议与会话集成测试
```

本项目是独立维护的社区分支，与 Cursor 官方无隶属关系。代码采用 [MIT 许可证](LICENSE)。
