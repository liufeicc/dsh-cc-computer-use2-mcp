# dsh-cc-computer-use2-mcp

Wires the local [cc-computer-use2](../cc-computer-use2/README.md) MCP server (Weston + Xwayland)
into DeepSeek Harness with **one independent process per root session**. Each session gets its
own Weston kiosk window, inner Xwayland primary app and private AT-SPI bus.

The existing `@local/dsh-cc-computer-use-mcp` plugin is intentionally left untouched. This new
plugin registers a separate `serverName` and model tools named:

```
mcp__cc-computer-use2__<rawName>
```

## What it adds

A Host plugin row in the currently selected profile:

```yaml
id: cc-cu2-per-agent
name: '@local/dsh-cc-computer-use2-mcp'
```

It mounts one `@deepseek-ai/dsh-mcp-client` on every root agent's own `agent.ctx`. Subagents
inherit the parent session's tools through DSH's scope chain and do not start another Weston
window.

## Workspace switch

The plugin participates in `@local/dsh-mcp-workspace-policy`:

- on activation it calls `declarePerAgent({ name: 'cc-computer-use2' })`;
- an unselected workspace starts no MCP process, no Weston window and no AT-SPI bus;
- checking/unchecking the server emits `mcp-workspace/changed`; the plugin mounts or disposes
  the live agents' fibers accordingly;
- when the policy service is absent it fails open and mounts every root session, as before.

Installation does **not** select the workspace. Select `cc-computer-use2` in that workspace's
MCP menu. Prefer ticking only the old or the new computer-use server to avoid two sets of
computer-use tools.

## Runtime requirements

0. In this profile, pnpm 9 hits a pre-existing optional-peer conflict between
   `dsh-see-now` and `dsh-blender-plugin` (`@deepseek-ai/dsh-tools@>=0.1.0 <2.0.0`).
   The machine was upgraded to pnpm 10.34.10 and installation succeeded. On a fresh
   machine use pnpm 10+, or repair those optional peer ranges first.
1. The current project entry must exist at the path configured as `command` in
   `cordis.patch.yml`:
   `/home/liufei/data/claude-workspace/dsh/cc-computer-use2/.venv/bin/computer-use2-mcp`.
2. The host must expose a usable X11 `DISPLAY`; the patch inherits it via
   `!!js process.env.DISPLAY`.
3. `@deepseek-ai/dsh-mcp-client` is resolved through the package-local `node_modules` symlink;
   the profile's `@local` link is created by the installer.

Weston window lifetime, single primary app, takeover icon rail, screenshot `include_mouse` and
fail-closed startup are implemented inside cc-computer-use2; see the
[cc-computer-use2 README](../cc-computer-use2/README.md).

## Offline test

```bash
node test/gating.mjs
```

The test uses a fake host and does not spawn real MCP processes.
