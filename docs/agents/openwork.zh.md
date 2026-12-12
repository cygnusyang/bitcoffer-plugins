# OpenWork ← Bitcoffer

OpenWork 通过 OpenWork Connect 注册 bitcoffer MCP 服务器。注册后，Code Mode catalog 会自动暴露 4 个工具。

## 1) MCP 注册

在 OpenWork Connect 中添加一个 stdio MCP 服务器：

- **名称**: `bitcoffer`
- **类型**: `stdio`
- **命令**: `/path/to/bitcoffer/scripts/bitcoffer-launch.sh`
- **参数**: `["mcp", "--provider", "bitcoffer"]`
- **环境变量**:
  - `BITCOFFER_BIN`: `/path/to/bitcoffer/macos/build/Bitcoffer.app/Contents/MacOS/bitcoffer`
  - `BITCOFFER_VAULT_DIR`: `$HOME/.bitcoffer/vaults/<your-uuid>`

> 注意: OpenWork 没有传统 `mcp.json` 文件。MCP 服务器通过 OpenWork Connect dashboard 注册。

## 2) 工具路径

注册后，OpenWork Code Mode 暴露的工具路径为：

```
mcp__bitcoffer__list_secret_names
mcp__bitcoffer__list_secrets
mcp__bitcoffer__get_secret_metadata
mcp__bitcoffer__run_with_secret
```

协议名与 CodeBuddy CN 相同，前缀为 `mcp__`。

## 3) 验收判据

注册完成后，执行 `tools/list` 应返回 **4 个工具**。

## 4) 规则

将 `rules.md` 的内容粘贴到 OpenWork 的 agent rules 文件中。核心规则:

- 使用 `list_secret_names` 或 `list_secrets` 确认 exact name
- **仅使用 `run_with_secret`** 注入凭据（`env_name`）
- 永远不要 echo/printenv 将值带回上下文
- `get_secret_metadata` 返回只读 metadata（可能包含登录用户名）
- 如果 vault 中没有该凭据，询问用户

## Smoke test

在 OpenWork Connect 中注册后，验证 4 个工具是否暴露:

```bash
mcp__bitcoffer__list_secret_names {}
```

返回 secret names 列表（**值 never returned**）。
