# Codex Auth Switcher

[English](#english) · [简体中文](#简体中文) · [Release v1.5.1](https://github.com/letdanceintherain/Codex-Auth-Switcher/releases/tag/v1.5.1) · [Changelog](CHANGELOG.md) · [MIT](LICENSE)

**Windows 10/11 x64** · [下载安装包 / Installer](https://github.com/letdanceintherain/Codex-Auth-Switcher/releases/download/v1.5.1/CodexAuthSwitcher-Setup-1.5.1.exe) · [便携版 / Portable ZIP](https://github.com/letdanceintherain/Codex-Auth-Switcher/releases/download/v1.5.1/CodexAuthSwitcher-1.5.1-win-x64.zip) · [SHA-256](https://github.com/letdanceintherain/Codex-Auth-Switcher/releases/download/v1.5.1/SHA256SUMS-1.5.1.txt)

## English

Switch between ChatGPT accounts and API profiles on one Windows PC, then continue in your existing local Codex chats. This is an independent open-source utility for people who use more than one login or Responses endpoint with the **same Codex home**.

### Download and upgrade

| Windows x64 | How to use it |
| --- | --- |
| [Installer v1.5.1](https://github.com/letdanceintherain/Codex-Auth-Switcher/releases/download/v1.5.1/CodexAuthSwitcher-Setup-1.5.1.exe) | Recommended. Run Setup for the current Windows user. Includes a Start menu entry, an optional desktop shortcut and an uninstaller. |
| [Portable v1.5.1](https://github.com/letdanceintherain/Codex-Auth-Switcher/releases/download/v1.5.1/CodexAuthSwitcher-1.5.1-win-x64.zip) | Extract the ZIP and run `CodexAuthSwitcher.exe`. No installation required. |
| [SHA-256 checksums](https://github.com/letdanceintherain/Codex-Auth-Switcher/releases/download/v1.5.1/SHA256SUMS-1.5.1.txt) | Compare the downloaded file's hash with its entry using PowerShell `Get-FileHash`. |

Both builds include the .NET runtime. Install Codex separately. Download the installer or portable ZIP under [Releases](https://github.com/letdanceintherain/Codex-Auth-Switcher/releases/latest), not GitHub's **Source code** archives. The binaries are unsigned.

**Upgrading?** Exit the switcher and run the installer over your existing installation, or replace the extracted portable executable. Keep the same Windows user and `CODEX_HOME` to reuse existing profiles. Check **v1.5.1** in the lower right. A portable executable does not make your credentials portable.

![English interface with sample profiles, including the current ChatGPT account and a selected API profile](docs/screenshots/main-en.png)

### Quick start

1. **Add an account.** Sign in normally in Codex. Open the switcher or choose **Refresh**. It automatically saves a newly recognized ChatGPT account and updates a matching snapshot. Check the **Current** badge before signing in to another account. **Capture ChatGPT** lets you save a named snapshot manually.
2. **Add an API.** Choose **New API Profile**. Enter a profile name, provider ID (for example `my-provider`), trusted base URL, supported model and key. Check the endpoint before saving. Saving creates a profile; switching applies it. No manual TOML or JSON edits are needed.
3. **Switch.** Finish running tasks and exit any standalone Codex CLI sessions. Select a profile and choose **Switch To Selected**. If Desktop is running, allow a normal close and restart, or close it yourself and retry. The blue outline marks the selection, and **Current** marks the active profile.
4. **Continue.** Reopen an existing chat. If a previous switch hid it or produced an `encrypted_content` or `item_id` error, finish any tasks, close Codex and choose **Repair chats**. Retry the original chat after restart. You do not need to switch accounts again.

Use **中文** or **English** in the header to change the interface language. The choice is saved for the current Codex home.

### What's new in v1.5.1

- **Compressed chats.** The switcher follows an indexed `.jsonl` path when only the corresponding `.jsonl.zst` exists. Repair also fixes stale provider headers for the current provider.
- **Safer recovery.** If a compressed conversation was reopened or changed after an interrupted replacement, recovery stops rather than overwriting newer content. Keep the recovery directory if prompted.
- **Key recovery.** A missing or unreadable API key no longer blocks other profiles. Select the affected profile, choose **Edit**, re-enter the key, save and switch.
- **Desktop UI.** A running indicator, clearer selection, scrollable details and version label make it easier to check the target before switching.

### Scope and privacy

- Requires local file-based Codex authentication (`cli_auth_credentials_store = "file"`) and, for API profiles, a compatible **Responses** endpoint. The app restores saved local credentials. It does not automate web login or transfer quotas. Expired credentials may require signing in again.
- A switch applies to **indexed, unarchived local chats** in the selected home. It does not isolate chats by account, sync machines or manage cloud-only conversations. Archived chats keep their original provider. Unarchive in Codex first if you want to switch one of them.
- **Use only trusted providers.** When you continue a conversation, Codex can send existing context to the selected endpoint. That provider must support the model and tools you use.
- Saved API keys and ChatGPT login snapshots use Windows DPAPI for the current user. Live `auth.json`, recovery files and old backups can contain readable credentials or conversation data. Never upload them with an issue.

### What the switcher changes

The switcher uses `CODEX_HOME` (default `%USERPROFILE%\.codex`) and honors `sqlite_home` / `CODEX_SQLITE_HOME`. It is **not an authentication-only file swap**. Codex filters chats by provider, so the switcher may also update local routing and replay records.

| Location | Behavior |
| --- | --- |
| `config.toml`, `auth.json` | Apply the selected credentials and managed model settings. A custom provider gets its own section. The built-in `openai` provider uses `openai_base_url`. ChatGPT restores the official route. Switching can clear a legacy user-level `OPENAI_BASE_URL` override. |
| `auth-switcher/` | Holds profiles, language settings, current selection and recovery data. |
| `state_5.sqlite`, `sessions/` | Synchronize the provider and, if a paginated file must grow, its active path. Preserve logical chat IDs and visible messages. Older layouts may require matching byte-offset updates in `thread_history_1.sqlite`. |
| `archived_sessions/`, `session_index.jsonl`, sidebar state | Not rewritten by the switcher. |

<details>
<summary>History compatibility, storage and interrupted switches</summary>

- Compatible plain paginated histories use a fixed-width header and an appended settings event. Compressed routing updates are streamed to a temporary file. In-place compressed replacements retain the original compressed file in the recovery point. When paginated records must grow, the old generation is retained for forks. Large histories can take additional time and disk space. Do not delete old history files manually.
- When an account, key, endpoint or provider changes, the switcher can detach incompatible opaque reasoning from replay, retaining visible summaries, messages and tool records. It follows required inherited prefixes and keeps opaque compaction and encrypted messages/tools. A model-only change or a normal token refresh for the same recognized account does not trigger this reset.
- A matching active profile with no pending work does not require a restart. **Repair chats** runs even on the current profile, keeps the account/configuration and leaves the last recovery point intact when nothing needs fixing.
- The latest recovery point lives in `CODEX_HOME/auth-switcher/backups/latest`. During preparation the previous point stays available while `pending` holds the new journal. An interrupted operation can be recovered on the next switch with Codex closed. Unclear dependencies, missing backups, locked files or conflicting changes can block recovery. Keep the backups and the error details.
- Indexed histories use the current `state_5.sqlite` layout. Unknown state versions, linked paths and missing, ambiguous or archived parent histories can block a switch. Without the state index, support is limited to unambiguous legacy histories. A new paginated generation may populate its cache only on first resume.

</details>

<details>
<summary>Build from source and run isolated checks</summary>

## Build and verify

Requirements: .NET 8 SDK; Inno Setup 6 for the installer.

```powershell
dotnet test .\CodexAuthSwitcher.sln -c Release
powershell -NoProfile -ExecutionPolicy Bypass -File .\publish.ps1 -Configuration Release -SkipTests
```

Outputs: `artifacts/publish/win-x64/CodexAuthSwitcher.exe` and `artifacts/installer/CodexAuthSwitcher-Setup-1.5.1.exe`.

The regression suite uses real SQLite databases and JSONL histories to test provider round-trips, message preservation, archive/sidebar metadata, WAL backups, rollback, quoted provider names, and Windows canonical paths. It also checks read-only no-op switching, credential/settings changes with locked histories, recovery-point rotation, automatic crash recovery, and reactivated archived conversations.

An optional smoke check reproduces provider filtering, creates two real forks, and reads/resumes all three conversations across providers using a real Codex app server. It uses generated conversations, fake credentials, loopback endpoints, and a temporary Codex home. The optional context check submits synthetic turns only to a local mock, verifying original, inherited and newly added messages reach subsequent model requests; no real provider is contacted.

```powershell
$env:SWITCHER_SMOKE_CLI = 'C:\path\to\codex.exe'
python .\tools\ContinuitySmoke\verify.py
# For a current desktop backend, also test paginated histories and inherited model context:
$env:SWITCHER_SMOKE_PAGINATED = '1'
$env:SWITCHER_SMOKE_CONTEXT = '1'
python .\tools\ContinuitySmoke\verify.py
```

The smoke test prints its temporary directory for inspection. Six provider switches include real resumes and stable paginated generation counts. `python tools/ContinuitySmoke/verify_reasoning.py` reproduces encrypted-reasoning rejection and verifies successful repaired turns and tool context in the original and a native fork, using fake credentials and a local Responses server. Encrypted-reasoning tests use Desktop backend 0.167.0-alpha.4.1; earlier routing tests also cover CLI 0.118.0 and Desktop 0.154.0-alpha.6.2 / 0.162.0-alpha.2. Loopback tests validate request construction, not a real provider's ciphertext authentication.

</details>

---

## 简体中文

Codex Auth Switcher 是一款独立开源的 Windows 工具，适合在同一台电脑、同一个 Codex 目录下使用多个 ChatGPT 账号或 API 的用户。切换后可以打开原来的本地会话继续工作。

### 下载与升级

| Windows 10/11 x64 | 使用方式 |
| --- | --- |
| [下载安装包 v1.5.1](https://github.com/letdanceintherain/Codex-Auth-Switcher/releases/download/v1.5.1/CodexAuthSwitcher-Setup-1.5.1.exe) | 推荐。双击安装，添加开始菜单入口，可选桌面快捷方式，支持卸载。 |
| [下载便携版 v1.5.1](https://github.com/letdanceintherain/Codex-Auth-Switcher/releases/download/v1.5.1/CodexAuthSwitcher-1.5.1-win-x64.zip) | 解压后运行 `CodexAuthSwitcher.exe`，无需安装。 |
| [下载 SHA-256 校验清单](https://github.com/letdanceintherain/Codex-Auth-Switcher/releases/download/v1.5.1/SHA256SUMS-1.5.1.txt) | 在 PowerShell 中用 `Get-FileHash` 计算下载文件的哈希值，再与清单中的同名文件对照。 |

两个版本均内置 .NET 运行时，需另行安装 Codex。请从 [GitHub Releases](https://github.com/letdanceintherain/Codex-Auth-Switcher/releases/latest) 下载安装包或便携版，不要下载 GitHub 自动生成的 **Source code** 源码包。当前程序和安装包未做代码签名。

**旧版升级**：退出切换器，运行安装包覆盖原安装目录，或替换便携版程序。使用原 Windows 用户和原 `CODEX_HOME` 即可沿用已有配置。打开后确认右下角显示 **v1.5.1**。便携版只免安装，不会把登录凭据一起带到其他电脑。

![中文版界面示例，绿色当前标签表示正在使用的账号，蓝框表示准备切换的 API 配置](docs/screenshots/main-zh.png)

### 使用方法

1. **收录 ChatGPT 账号**。首次在 Codex 中手动登录，打开切换器或点击 **刷新**。新账号会自动保存，已识别的账号会更新原快照。确认配置列表出现 **当前** 标记，再去登录下一个账号。也可以点击 **保存 ChatGPT 快照** 手动命名。
2. **添加 API**。点击 **新建 API 配置**，填写名称、提供商 ID（如 `my-provider`）、可信的接口地址、可用模型和密钥。保存前核对接口地址。保存只会建档，切换时才会写入 Codex 配置，无需手动编辑文件。
3. **切换配置**。先完成正在运行的任务，退出单独运行的 Codex CLI。蓝框表示选中项，绿色 **当前** 表示正在使用的配置。确认目标后点击 **切换到选中配置**。若桌面端仍在运行，可允许自动关闭并重启，或自行关闭后重试。
4. **继续原对话**。重新打开原会话即可。如果旧版切换后对话消失，或出现 `encrypted_content`、`item_id` 报错，请结束任务、关闭 Codex，点击 **修复续聊**。重启后再打开原对话，不用来回切换账号。

右上角可切换 **中文** 和 **English**，程序会记住当前 Codex 目录的语言选择。

### v1.5.1 更新

- **压缩会话**：索引指向 `.jsonl`、磁盘仅有 `.jsonl.zst` 时也能同步。修复续聊还会检查当前提供商下遗留的错误会话标记。
- **中断恢复**：若压缩会话在中断后被重新打开或另有改动，恢复时会停止覆盖，保护新增内容。遇到冲突请保留恢复目录。
- **密钥失效**：单个 API 密钥丢失或无法解密时，其他配置仍可使用。选中异常配置，点 **编辑**，重新输入密钥并保存后即可切换。
- **界面改进**：增加运行状态灯、选中高亮、可滚动的详情区及右下角版本号。

### 适用范围与隐私

- 需要 Codex 使用文件认证存储（`cli_auth_credentials_store = "file"`），API 需兼容 **Responses** 接口。切换器恢复已保存的登录状态，不自动操作网页登录，不转移额度。登录过期后请重新登录。
- 切换作用于当前目录中已索引、未归档的本地会话。不同账号之间不做对话隔离，不跨设备同步，不处理仅存于云端的对话。归档会话保留原提供商，如需切换请先在 Codex 中取消归档。
- **只使用可信接口**。继续旧对话时，Codex 可能将已有上下文发给选中的提供商。请先确认目标服务支持需要的模型和工具。
- 保存到配置中的 ChatGPT 登录凭据和 API 密钥使用当前用户的 Windows DPAPI 加密。实际使用的 `auth.json`、恢复点及历史备份可能含可读凭据或聊天内容，反馈问题时请勿上传。

### 文件与备份

程序读取 `CODEX_HOME`（默认 `%USERPROFILE%\.codex`），并遵守 `sqlite_home` 或 `CODEX_SQLITE_HOME` 设置。Codex 会按提供商筛选历史，因此切换器除了替换认证配置，还可能同步本地会话的提供商和续聊记录。

| 位置 | 处理方式 |
| --- | --- |
| `config.toml`、`auth.json` | 应用认证和受管理的模型配置。自定义提供商使用独立配置段，内置 `openai` 使用 `openai_base_url`。切回 ChatGPT 时恢复官方路由。切换时可能清除旧的用户级 `OPENAI_BASE_URL` 覆盖值。 |
| `auth-switcher/` | 保存账号配置、语言偏好、当前选择和恢复数据。 |
| `state_5.sqlite`、`sessions/` | 同步提供商，分页记录需要扩展时更新活动文件路径。保留会话 ID 和可见消息。旧格式可能还需校正 `thread_history_1.sqlite` 中的字节位置。 |
| `archived_sessions/`、`session_index.jsonl`、侧栏状态 | 切换器不改写这些内容。 |

<details>
<summary>历史兼容、磁盘占用与中断恢复</summary>

- 兼容的普通分页历史只等长更新头部并追加设置记录。压缩历史通过临时文件流式处理，原位替换时在恢复点保留原压缩文件。分页记录需要扩展时，保留原文件供分支引用。历史较多时可能需要额外时间和磁盘空间，请勿手动删除旧历史。
- 跨账号、密钥、接口或提供商时，程序会隔离不能复用的加密推理状态，保留可见摘要、消息和工具记录，并按需处理分支引用的父历史。仅修改模型、同一账号正常刷新令牌不会触发该重置。
- 已启用且无需同步的配置不需要重启。**修复续聊** 可以在当前配置上执行，不切换账号。没有需要修复的记录时不会替换原恢复点。
- 最近一次恢复点位于 `CODEX_HOME/auth-switcher/backups/latest`。切换时 `pending` 暂存新数据和日志，成功后替换上一恢复点。异常中断后，下次操作会尝试在 Codex 关闭时恢复。遇到文件锁定、缺失备份或独立修改，请保留备份和错误信息。
- 当前支持 `state_5.sqlite`。未知数据库版本、链接路径或缺失、重复、已归档的父历史可能导致操作停止。没有索引时只支持归属明确的旧格式历史。新分页文件可能要在第一次恢复对话时才会生成缓存。

</details>

[完整更新记录](CHANGELOG.md) · [MIT 许可证](LICENSE) · [反馈问题](https://github.com/letdanceintherain/Codex-Auth-Switcher/issues)
