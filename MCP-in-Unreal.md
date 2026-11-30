# Connecting Unreal Engine 5.8 to Claude (MCP) — Setup & Workflow Tutorial

Nov 30, 2026 · @nicolas

## Overview

Unreal Engine 5.8 includes an official plugin, **Unreal MCP**, that lets Claude work directly inside the Unreal Editor. Once it is connected, you can ask Claude in plain language to place actors, change properties, edit Blueprints and materials, build PCG graphs, set up Sequencer shots, or install Fab assets.

The connection has four parts. The Unreal Editor runs a small MCP server on your own computer at `http://127.0.0.1:8000/mcp`. The Claude desktop app cannot talk to that address directly, so a small adapter called `mcp-remote` (run with `npx`) connects the two.

&#91;embedded content: connection chain · 3 parts on one computer\]

**What you need**

- Unreal Engine **5.8** (the MCP plugin is experimental in this version)
- The **Claude desktop app** on the same computer
- **Node.js** installed (it provides `npx`)
- About 15 minutes for the first setup

The Unreal plugin is labelled experimental. Try it on a copy of a project first.

## Setup, step by step

**Video walkthrough:** Epic's [How to Set Up Unreal MCP in UE 5.8](https://www.youtube.com/watch?v=sudSws4rauU&t=109s) shows the Unreal side in seven steps. It connects Claude Code (the command-line tool), not the desktop app, so for the Claude part follow steps 4–8 below.

1. **Check Node.js.** Open Terminal and run `node -v`. A version number (for example `v22.x`) means you are ready. "Command not found" means you must install Node.js from nodejs.org first.
2. **Enable the plugins in Unreal.** Open your project in UE 5.8. Go to **Edit → Plugins**. Search for **MCP** and check that **Unreal MCP** (`ModelContextProtocol`) is on. Then search for **All Toolsets** and turn it on. Restart the editor when asked.
   - Without All Toolsets, Claude only sees two tool groups (Fab and Agent Skills) and cannot edit the scene.
   - Leave **GASToolsets** off. It is experimental.
3. **Start the server.** The server should start on its own (**Auto Start Server** is on by default). If it does not, type this in the **Cmd** box at the bottom of the editor:
   - `ModelContextProtocol.StartServer`
   - Wait for the Output Log line `Created new HttpListener on 127.0.0.1:8000`.
4. **Find the full path of npx.** In Terminal, run `which npx`. Copy the answer, for example `/usr/local/bin/npx`.
5. **Edit the Claude desktop config.** In the Claude desktop app, open **Settings → Developer → Edit Config**. Open `claude_desktop_config.json` in TextEdit. Turn off **Edit → Substitutions → Smart Quotes** first. Inside `"mcpServers"`, add this entry (use your own npx path):

```json
"unreal-mcp": {
  "command": "/usr/local/bin/npx",
  "args": ["-y", "mcp-remote", "http://127.0.0.1:8000/mcp"]
}
```

6. **Check the commas.** The entry before `"unreal-mcp"` must end with `},`. Do not change the other servers in the file. Save with ⌘S.
7. **Restart Claude.** Keep Unreal open. Quit Claude with **⌘Q** (closing the window is not enough), then open it again.
8. **Check the status.** In **Settings → Developer**, `unreal-mcp` should show as running, not **Failed**.
9. **Test it.** Start a **new chat** and ask: "Can you list the Unreal toolsets?" You should see a long list (Scene, Actor, Blueprint, Material, Sequencer, PCG, and more).

## Troubleshooting

Most problems show up in **Settings → Developer → unreal-mcp → View logs**. Read the last lines of the log and match them to this table.

| What you see | Cause | Fix |
| --- | --- | --- |
| `unreal-mcp` is not in the Developer list | Unreal's tutorial config (`.mcp.json` with `"type": "http"`) was used. That file is for Claude Code, not the desktop app | Use the `mcp-remote` entry from step 5 in `claude_desktop_config.json` |
| "Failed" + "Server disconnected", no other detail | Claude cannot find `npx` | Put the full path from `which npx` in `"command"` |
| `npm error code EACCES` and "cache folder contains root-owned files" | An old `sudo npm` command left files owned by root | Run `sudo chown -R 502:20 "/Users/<you>/.npm"` in Terminal (use the exact line from your log), then restart Claude |
| `ECONNREFUSED 127.0.0.1:8000` | Unreal is closed, or its MCP server is not running | Open Unreal, run `ModelContextProtocol.StartServer`, then restart Claude |
| Connected, but only **Fab** and **Agent Skills** toolsets | The toolset plugins are not enabled | Enable **All Toolsets**, restart Unreal, run `ModelContextProtocol.RefreshTools`, restart Claude |
| Tools disappear in the middle of work | Claude desktop was quit or the Mac went to sleep | Wake the Mac, open Unreal first, then Claude |

**Quick server test.** In Terminal, run `curl -i http://127.0.0.1:8000/mcp`. Any HTTP reply means the server is up. "Connection refused" means it is not running.

## Every session: checklist and good practice

The order matters: **Unreal first, Claude second.** If Claude opens first, `unreal-mcp` shows Failed until you restart Claude.

1. Open the Unreal project. Check that the Output Log shows the MCP server on `127.0.0.1:8000`.
2. Open (or restart with ⌘Q) the Claude desktop app.
3. Start a new chat and give Claude the task.

**Good practice**

- **Save before and after** a batch of changes. Some MCP edits cannot be undone with Ctrl+Z.
- **Check the result** in the viewport after each step, before asking for the next one.
- **Stop Play-In-Editor** before asking Claude to create or edit assets.
- **Protect project data.** Unreal's licence says you must make sure your AI provider does not train on data sent through the plugin. Check the privacy setting in your Claude account (the option to help improve the models) before connecting a real project.

**Sources:**

- [Unreal MCP in Unreal Editor — Epic Games documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-mcp-in-unreal-editor)
- [How to Set Up Unreal MCP in UE 5.8 — Unreal Engine (YouTube)](https://www.youtube.com/watch?v=sudSws4rauU&t=109s)
