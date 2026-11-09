## AI assistants for Unity

| | **Unity AI** (Unity's own) | **Coplay** (paid plugin) | **Coplay using MCP** |
|---|---|---|---|
| Made by | Unity | Coplay (a startup) | Coplay, open source |
| Location | Inside the Unity Editor | Inside the Unity Editor | Outside Unity: Claude, or another |
| AI models | Third-party models (Gemini) | Coplay's model | Whichever AI you connect <br>(e.g. Claude) |
| Cost | $10/month for 1,000 credits | Coplay subscription | AI app subscription |
| Status | Unity 6 only | Commercial | Community project, regularly updated |
| Strengths | Built in; generates sprites, textures and animations; explains console errors; can undo its changes | More tools (about 86), understands images and assets, learns your project | Works with any AI |

## Free Coplay using MCP
With Unity AI or CodPlay AI, you can use AI from the editor. The **MCP (Model Context Protocol)** requires the installation of an extension inside Unity and in your AI. MCP is an open standard that lets an AI assistant use outside software. The MCP for Unity server runs inside the Unity Editor and carries out the AI's requests (read scripts, add components, save scenes…). It is launched with `uvx`, so [uv](https://docs.astral.sh/uv/) must be installed.

## Unity and AI
Unity uses MCP (Model Context Protocol), an open standard that lets an AI assistant use outside software through a common “plug”. An MCP server is a small program that tells the AI “here are the tools you can use”, and then carries out the AI’s requests. In this case, the MCP for Unity server sits inside Unity. When the AI ask it to read a script, add a component or save the scene, it does that in your Editor. It’s like a USB port for AI: Claude, ChatGPT, Cursor and others can all plug into the same server.

## What can AI do for you?

**Build and edit scenes**: Create, move, rotate, scale, rename or delete objects, and organise them into parents and groups.
Add and set up components: colliders, Rigidbodies, lights, cameras, audio, and your own scripts.
Model simple architecture with ProBuilder (walls, floors, openings, stairs), which suits quick massing studies.
Create and edit prefabs, materials, shaders, textures, VFX and UI. Load, create and save scenes, and manage build settings.

**Write and fix code**: Write new C# scripts, edit existing ones, and check that they compile.
Read the Console for errors and fix them. Run editor code directly, for example to rename 200 objects or place trees along a path.

**Assets and packages**: Import models such as FBX, OBJ and Blender files, and organise assets.
Install or remove packages (XR Interaction Toolkit, ProBuilder and so on). Generate images, audio or 3D models as placeholders, if that’s enabled in your setup.

**Testing and output**: Enter and leave Play mode, and take screenshots from the scene or game cameras so I can check results visually. Run tests, run the profiler, and start builds.

## Installation
MCP for Unity by Coplay which works well with version Unity 6.3. 
1. You need [uv](https://docs.astral.sh/uv/), which handles the Python 3.10+ server. On a Mac you can install it in Terminal with `brew install uv` or `curl -LsSf https://astral.sh/uv/install.sh | sh`. For PC, see below for the complete install.

2.Add the package to your project. In Unity, open Window → Package Manager → + → Add package from git URL… and paste:
`https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main`

3. Connect it to Claude. In Unity, open Window → MCP for Unity. Make sure the server shows as running (start it if there’s a button), then click Configure All Detected Clients. If Claude Desktop is listed on its own, configure that one. This writes the server entry into Claude Desktop’s config.

4. Restart the Claude desktop app completely (quit and reopen it). It only loads new MCP servers at launch.
Keep Unity open with your project loaded whenever you want me to work in it. The server talks to the live Editor.

## Install 'UV'

uv is a free tool made by the company Astral that installs and manages Python and Python packages. It’s written in Rust, which makes it much faster than Python’s usual tools. It does several jobs in one program: You don’t install Python separately: you install uv, and uv downloads and manages Python for you. 

On Windows:
1. Install uv. Open PowerShell (Start menu → type “PowerShell”) and run:

`powershell` </br>
`powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`

2. Close PowerShell and open a new window so it picks up the new uv command. Check it worked:
`powershell` </br>
`uv --version`

3. Install Python 3.10 or newer:
`powershell` </br>
`uv python install 3.12`

For MCP for Unity specifically: step 3 is optional. The server runs through uv, which fetches a suitable Python version automatically the first time. 

After installing uv: restart Unity, open Window → MCP for Unity and click Configure for Claude Desktop (if you use Claude).
Fully quit and reopen the Claude desktop app. If the MCP window still says uv isn’t found, it usually means Unity was opened before uv was installed. Restarting Windows sorts out the PATH.

## Prompt Guide

Master the art of [contextual prompting](https://docs.coplay.dev/getting-started#the-optimal-prompt-formula) to receive precise, actionable results. Effective communication is key to efficiency. By organising your requests using a clear framework, you eliminate guesswork and ensure the output—be it code, refactoring, or scene analysis—is always ready to use in your Unity project.

###The Optimal Prompt Formula

A great prompt is always focused: What is happening? ➡️ What should happen? ➡️ Where should it go?

1. Initial State (The Context)
Define where you are starting. Include the necessary background, the existing issue, or the component you plan to modify.
_Example: “I have a third-person camera system using Cinemachine. The shake on impact is jarring.”_

2. Desired Outcome (The Goal)
State exactly what you want the AI to deliver. Be specific about the functionality and the performance criteria.
_Example: “Refactor the camera script to smoothly ramp up and then immediately decay the shake effect over 0.75 seconds to feel more natural.”_

3. Response Specifications (The Format)
Tell the AI where the change should happen and how the output should be structured.
_Example: “Provide the full C# script for @CameraControl.cs with the new logic, ensuring all public fields are serialized.”_

##Always Reference Assets

Avoid generalized language. Use file pinning (like the @ symbol) to ensure Coplay is working on the correct scripts, prefabs, or scenes. Example: “Please update the PlayerAttack() function inside @MeleeCombatSystem.cs to…” rather than: “Fix the player’s attack script…”. If AI generates an incorrect or incomplete response, resist the urge to debug it conversationally within the same thread, create a new thread.

##Average cost per prompt

### Anthropic (Claude)
*Strongest at coding, especially agentic and multi-file work.*

| Model | Avg. cost / prompt | Best use case |
| :- | :-: | :- |
| **Claude 4.5 Opus** | $0.110 | Multi-file refactors |
| **Claude 4.5 Sonnet** | $0.100 | Favoured by Unity developers |
| **Claude 4.5 Haiku** | $0.025 | Fast edits and sub-tasks |
| **Claude 3.7 Sonnet** | $0.026 | Hybrid reasoning (standard or thinking mode) |
| **Claude 3.5 Sonnet** | $0.082 | Legacy model, for project consistency |

### OpenAI models
| Model | Avg. cost / prompt | Best use case |
| :- | :-: | :- |
| **GPT-5.2** | $0.032 | High-stakes professional logic |
| **GPT-5.1** | $0.031 | High-throughput reasoning |
| **GPT-5.1 Codex** | $0.030 | Complex C# architecture |
| **GPT-5.1 Codex Max** | $0.023 | Large files: deep context, processing and scanning |
| **GPT-4.1** | $0.035 | Stable legacy option (higher average cost) |

### Google & specialised models

| Model | Avg. cost / prompt | Best use case |
| :- | :-: | :- |
| **Gemini 3 Pro** | $0.140 | Large-scale codebase ingestion |
| **Gemini 2.5 Pro** | $0.062 | Reliable wide-context tasks |

*Average cost of one prompt and response when using your own API key, based on real-world usage.*

## Sources
[Coplay vs Unity MCP](https://www.coplay.dev/blog/comparing-coplay-and-unity-mcp)<br>
[Coplay docs – Prompt cost](https://docs.coplay.dev/getting-started/promptcost)<br>
[Unity AI](https://unity.com/features/ai)<br>
[MCP for Unity on GitHub](https://github.com/CoplayDev/unity-mcp)

