---
name: unreal-claude
description: "Set up and use UnrealClaude, the Unreal Engine 5.7 editor plugin and MCP bridge by Natfii. Use when the user wants Claude to control a running Unreal Editor (actors, levels, Blueprints, materials, Enhanced Input), or to install, connect or troubleshoot UnrealClaude."
---

# UnrealClaude

Upstream: https://github.com/Natfii/UnrealClaude (reviewed at `1f978379f0ff9d3af2b3e4032131cc003fa04dcb`).
This is a wrapper written for this repository. UnrealClaude ships no skill of its
own; its code is not vendored here.

## Check first

UnrealClaude works only on the computer that runs Unreal Editor 5.7. It cannot
run in a Claude Code cloud session: there is no editor there, and the bridge
talks to `http://localhost:3000`. If this is a cloud session, say so and give the
user the steps below instead of trying them.

Needed: Unreal Engine 5.7, its C++ toolchain, Node.js 18+, Claude Code signed in.

## Install (on the user's computer)

1. Clone with the bridge submodule, outside version control (`/external/` is ignored):

   ```bash
   git clone --recurse-submodules https://github.com/Natfii/UnrealClaude.git external/UnrealClaude
   git -C external/UnrealClaude checkout 1f978379f0ff9d3af2b3e4032131cc003fa04dcb
   git -C external/UnrealClaude submodule update --init
   ```

2. Build. Use `RunUAT.bat` and `Win64` on Windows, `RunUAT.sh` with `Linux` or `Mac` elsewhere:

   ```bash
   "<UE_PATH>/Engine/Build/BatchFiles/RunUAT.sh" BuildPlugin -Plugin="<ABSOLUTE_PATH>/external/UnrealClaude/UnrealClaude/UnrealClaude.uplugin" -Package="<OUTPUT_PATH>" -TargetPlatforms=Linux
   ```

3. Copy the build output to `<UnrealProject>/Plugins/UnrealClaude/`.
4. Run `npm install` in `<UnrealProject>/Plugins/UnrealClaude/Resources/mcp-bridge`.
5. Open the project. The editor starts the server on port 3000. The chat panel is
   under Tools > Claude Assistant.

Platform details: `INSTALL_LINUX.md` and `INSTALL_MAC.md` in the clone.

## Connect Claude Code

Local scope keeps the machine-specific path out of the repository:

```bash
claude mcp add unrealclaude --scope local -e UNREAL_MCP_URL=http://localhost:3000 -- node "<UnrealProject>/Plugins/UnrealClaude/Resources/mcp-bridge/index.js"
```

Restart Claude Code, then call `unreal_status` to confirm the connection. "NOT
CONNECTED" means the editor is closed, the plugin is disabled, or the port differs.

## Use the tools

- Prefer the MCP tools to reading `.uasset` or `.umap` files: they see the live editor.
- Blueprint, animation, character, Enhanced Input, material and asset edits go
  through the `unreal_ue` router with `domain`, `operation` and `params`. Simple
  tools are called directly, such as `unreal_spawn_actor` and `unreal_asset_search`.
- Call `unreal_get_ue_context` for UE 5.7 API notes before writing engine code.
- At most 4 tasks run at once. Never edit one object from two calls. Run
  `open_level`, `delete_actors` and script execution alone.
- Read the state back after a change (`unreal_get_level_actors`, `unreal_blueprint_query`).
  Upstream says Blueprint editing still has bugs.

## Safety: tell the user before they install

- The in-editor chat panel starts Claude Code with `--dangerously-skip-permissions`
  (`ClaudeCodeRunner.cpp`), so its edits and shell commands are not confirmed.
  Commit the project first. Connecting your own Claude Code session through the
  bridge keeps the normal permission prompts.
- Leave "Auto-approve script execution" off, and leave `run_console_command`
  hidden: it can reach the Python interpreter.
