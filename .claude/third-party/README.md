# Third-party components

| Component | Source | Version | In this repository | Licence |
| --- | --- | --- | --- | --- |
| Claude Code Game Studios | https://github.com/Donchitos/Claude-Code-Game-Studios | 1.3.0, `abc0de79d6ceb0b5d7aa693945849b3937afbe6a` | Copied: `.claude/`, `CLAUDE.md`, `project.yaml`, `design/`, `docs/`, `production/`, `src/`, `studio-tests/`, root dotfiles | MIT |
| ACE-Step 1.5 skills | https://github.com/ace-step/ACE-Step-1.5 | `2e59c9d00d62c86ddb3d3b779203a20663f001f7` | Copied: `.claude/skills/acestep*` | MIT |
| Graphify skill | https://github.com/Graphify-Labs/graphify | 0.9.140 (`graphifyy` on PyPI) | Copied: `.claude/skills/graphify` | Apache-2.0, with MIT parts |
| Godot MCP | https://github.com/Coding-Solo/godot-mcp | 0.1.1 (`@coding-solo/godot-mcp` on npm) | Referenced in `.mcp.json` | MIT |
| UnrealClaude | https://github.com/Natfii/UnrealClaude | `1f978379f0ff9d3af2b3e4032131cc003fa04dcb` | Wrapper skill only | MIT |
| NVIDIA MotionBricks | https://github.com/NVlabs/motionbricks | `54fc563aeaaf819a753d72cc9fdc6713989cdd43` | Wrapper skill only | Apache-2.0 code; models and sample motions differ |

Local changes: an "Additional Tools" section in `CLAUDE.md` and extra entries in
`.gitignore`. Graphify's optional hooks were left out because they call a
`graphify` command that is not installed in every session.
