# Cursor BYOK Revived

[简体中文](README-CN.md) · [Download](https://github.com/ewbang/cursor-byok-revived/releases/latest) · [Report an issue](https://github.com/ewbang/cursor-byok-revived/issues)

Choose your own model in Cursor and use it for Agent conversations and tool calls. The desktop app runs a local gateway that forwards requests for that model to the provider you configure.

**v1.0.2 fixes a chat startup failure in Cursor 3.36.4.** If the model test passes but sending a message returns HTTP 400 with `BidiAppend data_binary`, upgrade the gateway. It now reads both binary and hex-encoded messages from Cursor.

## Download for Windows x64

| [v1.0.2 release](https://github.com/ewbang/cursor-byok-revived/releases/tag/v1.0.2) | How to use it |
| --- | --- |
| [Installer EXE](https://github.com/ewbang/cursor-byok-revived/releases/download/v1.0.2/Cursor-BYOK_1.0.2_x64-setup.exe) | Run the setup wizard for a standard installation. |
| [Portable ZIP](https://github.com/ewbang/cursor-byok-revived/releases/download/v1.0.2/cursor-byok-1.0.2-windows-amd64.zip) | Extract the archive to a permanent folder and run `cursor-byok-desktop.exe`. |
| [SHA-256 checksums](https://github.com/ewbang/cursor-byok-revived/releases/download/v1.0.2/SHA256SUMS.txt) | Compare the downloaded file with the output of PowerShell’s `Get-FileHash`. |

Choose one package. If you are upgrading, quit the previous version from the system tray first. Both packages have Tauri updater signatures. The installer has no Windows Authenticode signature.

## Start your first conversation

1. Launch the gateway and select **Cursor** in the model configuration section. If Cursor already uses a proxy, record its settings before continuing.
2. Initialize the local certificate authority (CA) and follow the prompts to trust it on your device. The gateway configures Cursor’s local proxy and uses the certificate to inspect HTTPS requests sent through it.
3. Add a model. Choose the protocol your provider supports and enter the service URL, API key and model ID. You can choose any display name. The model ID must match the provider’s identifier.
4. Save and test the model. Once you receive a response, keep the gateway running and fully restart Cursor.
5. Open a new chat, select the model by name and send a short message. Check the gateway’s call details to confirm which model responded.

![Model configuration in Cursor BYOK](images/en-model-1.png)

### Choose a protocol

Match the endpoint in your provider’s documentation to the protocol below. A model may support more than one endpoint.

| Example path | Protocol |
| --- | --- |
| `/v1/chat/completions` | OpenAI Chat Completions |
| `/v1/responses` | OpenAI Responses |
| `/v1/messages` | Anthropic Messages |

> Your provider may receive messages, code context and tool results, and may charge for usage. Only connect providers you trust. The gateway stores settings and call records locally. Remove keys, private conversations and source code before sharing logs.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Model test returns 401 or 403 | Check the API key, service URL and model permissions. |
| Test passes but the model is missing | Confirm the local CA is trusted and the proxy is enabled. Fully restart Cursor and open a new chat. |
| No matching call appears in the gateway | Select your model explicitly. `Auto` uses Cursor’s own service. |
| The `data_binary` error persists | Quit the previous tray process and start v1.0.2 or later from this repository. |
| Chat works but Tab completion fails | Check the separate Tab service under system settings. |

When [reporting an issue](https://github.com/ewbang/cursor-byok-revived/issues), include your OS, Cursor and gateway versions, protocol, model test result and redacted error. Windows logs are under `%USERPROFILE%\.cursor-byok-v3\logs`.

## Run from source

Install stable Rust, Node.js 22, npm and the [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/). From the repository root, run the following commands.

```sh
npm --prefix apps/desktop ci
npm --prefix apps/desktop run tauri:dev
```

Use a second terminal to check the frontend and run the protocol and conversation tests.

```sh
npm --prefix apps/desktop run check
cargo test --locked -p cursor-server --test connect_wire --test interrupt
```

### Request flow

```text
Cursor → local proxy → decoder → conversation → Agent loop ⇄ model provider
                                                 ├─ tool results → resume loop
                                                 ├─ messages and calls → SQLite
                                                 └─ streamed output → Cursor
```

```text
apps/desktop/       # Desktop application
├── src/            # React settings and call history
└── src-tauri/      # Window, tray, embedded server and updates
server/src/         # Gateway runtime
├── local_app/      # Cursor proxy and certificate settings
├── api/            # Cursor requests and /byok/v1 endpoints
├── cursor/         # Conversations, context and tool dispatch
├── run/            # Model loop and interruption handling
├── provider/       # Provider protocol adapters
└── store/          # SQLite persistence
protocols/cursor/   # Protobuf message definitions
server/tests/       # Protocol and conversation integration tests
```

This independent community fork is unaffiliated with Cursor. See the [MIT license](LICENSE).
