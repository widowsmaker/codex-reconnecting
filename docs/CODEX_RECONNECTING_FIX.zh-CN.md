# Codex `reconnecting` 修复方案（Windows）

## 目标

将 Codex 高频 `Reconnecting...` 问题收敛到可验证的最小修复路径，避免“盲改配置”。

## 最小修复顺序

1. 统一代理端口（默认 `7897`）
2. 让 Codex 继承系统环境变量
3. 完整重启 Codex 客户端
4. 仍失败时再做状态文件重建（先备份）

## 建议变量

```powershell
[Environment]::SetEnvironmentVariable("http_proxy",  "http://127.0.0.1:7897", "User")
[Environment]::SetEnvironmentVariable("https_proxy", "http://127.0.0.1:7897", "User")
[Environment]::SetEnvironmentVariable("HTTP_PROXY",  "http://127.0.0.1:7897", "User")
[Environment]::SetEnvironmentVariable("HTTPS_PROXY", "http://127.0.0.1:7897", "User")
[Environment]::SetEnvironmentVariable("ALL_PROXY",   "http://127.0.0.1:7897", "User")
[Environment]::SetEnvironmentVariable("NO_PROXY",    "localhost,127.0.0.1,::1", "User")
```

## Codex 配置项

在 `~/.codex/config.toml` 增加：

```toml
[shell_environment_policy]
inherit = "all"
```

## 验证命令

```powershell
$vars='http_proxy','https_proxy','HTTP_PROXY','HTTPS_PROXY','ALL_PROXY','NO_PROXY'
foreach($v in $vars){ "{0}={1}" -f $v, [Environment]::GetEnvironmentVariable($v,'User') }
```

## 进阶排查（仅当前三步失败时）

1. 备份 `~/.codex/` 目录（含 `config.toml`、`.codex-global-state.json`、`state_*.sqlite`）
2. 重建 `.codex-global-state.json`
3. 检查日志关键字：`reconnecting`、`websocket`、`timeout`
4. 排查 `timeout waiting for child process to exit`（子进程未退出导致）

## 变更纪律（推荐）

执行任何写入前先输出“变更备案”，并等待明确批准；可直接使用：

- `CODEX_RECONNECT_备案提示词.txt`

