# dsh-cc-computer-use2-mcp

把本地的 [cc-computer-use2](../cc-computer-use2/README.md) MCP server（Weston + Xwayland）接入
DeepSeek Harness：**每个 root 会话一份独立进程**，每个会话各有一个自己的 Weston kiosk 窗口、
内层 Xwayland 主应用和私有 AT-SPI 总线。

## 本包提供了什么

Host 插件行：

```yaml
id: cc-cu2-per-agent
name: '@local/dsh-cc-computer-use2-mcp'
```

它在每个 root agent 自己的 `agent.ctx` 上挂一份 `@deepseek-ai/dsh-mcp-client`，模型工具表因此
多出 17 个工具，命名格式：

```
mcp__cc-computer-use2__<原工具名>
```

例如 `mcp__cc-computer-use2__get_ui_tree`、`mcp__cc-computer-use2__launch_app`、
`mcp__cc-computer-use2__screenshot`。

旧插件 `@local/dsh-cc-computer-use-mcp` 保持不动，它的工具仍叫
`mcp__cc-computer-use__*`；两个插件可以并存，也可以分别在工作区 MCP 菜单里勾选。

## 工作区开关

与旧插件一样接入了 `@local/dsh-mcp-workspace-policy`：

- 加载时调用 `declarePerAgent({ name: 'cc-computer-use2' })`，MCP 菜单里会出现
  `cc-computer-use2` 这一项；
- **当前工作区没有勾选时，不会启动 MCP 进程、Weston 窗口或 AT-SPI 总线**；
- 在菜单里勾选/取消后，策略服务发 `mcp-workspace/changed`，本插件对活会话就地挂载
  / `fiber.dispose()` 卸载；
- 如果策略服务不存在（没装或旧版本没有 `declarePerAgent`），fail open，仍按旧逻辑
  每个 root 会话挂一份，不能因为策略缺失让工具消失。

> 安装本插件不会自动勾选工作区。请到工作区 MCP 菜单里勾选 `cc-computer-use2`；
> 推荐一次只勾选旧版或新版其中之一，避免同一会话出现两套电脑操作工具和两个 Weston 窗口。

## 为什么每个 root agent 一个进程

一个 cc-computer-use2 MCP server 进程对应一个可见 Weston 窗口、一个主应用、一条私有
AT-SPI 总线（`atspi_init()` 是进程级一次性的，不能在一个进程里安全切多条总线）。
如果 DSH 只挂一个 profile 级 MCP client，所有会话会共用同一窗口、同一鼠标焦点和同一份
ref 表。本插件监听 `agent/created`，为每个 root agent 挂独立的 mcp-client。

subagent 与主 agent 协作同一个任务，应该看到父会话的工具。DSH 的工具视图沿 scope 祖先链
继承，所以本插件不对 subagent 单独挂载；子会话直接用父会话的 Weston 窗口。

`agent.ctx` 随 agent 销毁自动回卷，MCP 子进程退出后，cc-computer-use2 会通过 atexit/清理
逻辑回收 Weston、接管按钮和私有 AT-SPI 总线。

## 热重载和策略晚到

- 热重载时旧实例挂在 agent 上的 fiber 存在
  `agent[Symbol.for('dsh-cc-computer-use2-mcp/mounted-fiber')]`。新实例认领它，按最新选择
  保留或卸载，不会挂出两个同 serverName 的 MCP 进程。
- 策略服务是可选依赖；策略晚到时本插件会重新对账活 root agent。
- `agents` 服务就绪时补一次对账，覆盖插件晚装/热重载前已经存在的会话。

## 安装和环境

本包已通过 `plugin_manager install_bundle` 安装到当前 `web` profile。它需要的环境：

0. 安装/重装本 profile 的前置条件：当前 profile 同时存在 `dsh-see-now` 与
   `dsh-blender-plugin` 的可选 peer 依赖，pnpm 9 会因
   `@deepseek-ai/dsh-tools@>=0.1.0 <2.0.0` 无匹配稳定版报错；本机已升级到 pnpm
   10.34.10 并通过安装器成功安装。换机器时请使用 pnpm 10+，或先修复这两个可选
   peer 的版本范围。
1. `cc-computer-use2` 工程当前 `.venv` 中存在入口
   `/home/liufei/data/claude-workspace/dsh/cc-computer-use2/.venv/bin/computer-use2-mcp`。
   如果移动工程或重建 venv，请同步修改 `cordis.patch.yml` 的 `command`。
2. 宿主 `DISPLAY` 可用（GNOME/X11 下验证）；配置里用 `!!js process.env.DISPLAY` 继承。
3. 包内的 `@deepseek-ai/dsh-mcp-client` 通过 `node_modules` 软链解析；profile 的
   `@local` 软链由安装器建立。换机器或重装后按旧插件 README 的方式重建。

本插件只负责挂载 MCP 进程；Weston/Xwayland、单主应用、用户接管图标栏、截图
`include_mouse`、启动失败 fail-closed 等行为都在 cc-computer-use2 MCP server 内实现，
详见 [cc-computer-use2 README](../cc-computer-use2/README.md)。

## 离线测试

```bash
node test/gating.mjs
```

测试不启动真实 MCP 进程：用假 ctx 验证工作区勾选、取消即卸载、subagent 不挂、策略缺失
fail-open、热重载认领旧 fiber 等门控逻辑。依赖包内的 `node_modules/@deepseek-ai/dsh-mcp-client`
软链存在。

## 许可证

MIT，详见 [LICENSE](LICENSE)。图标和本地化元数据为本工程原创/自带资源。
