## Unity and AI
## AI assistants for Unity

| | **Unity AI** (Unity's own) | **Coplay** (paid plugin) | **MCP for Unity** (what we use) |
|---|---|---|---|
| Made by | Unity | Coplay (a startup) | Coplay, open source |
| Where the chat is | A panel inside the Unity Editor | A panel inside the Unity Editor | Outside Unity: Claude, or another AI app |
| AI models | Third-party models chosen by Unity (Gemini is mentioned) | Coplay's own Unity-tuned setup | Whichever AI you connect (e.g. Claude) |
| Cost | Included in Pro/Enterprise; Personal: 14-day trial, then about $10/month for 1,000 credits | Paid subscription | Free (MIT licence); you only pay for your AI app |
| Status | Open beta since May 2026, Unity 6 only | Commercial product | Community project, regularly updated |
| Strengths | Built in; generates sprites, textures and animations; explains console errors; can undo its changes | More tools (about 86), understands images and assets, learns your project | Works with any AI, free, open code, nothing tied to one company |

**MCP (Model Context Protocol)** is an open standard that lets an AI assistant use outside software. The MCP for Unity server runs inside the Unity Editor and carries out the AI's requests (read scripts, add components, save scenes…). It is launched with `uvx`, so [uv](https://docs.astral.sh/uv/) must be installed.

*Prices and features as of November 2026; check the vendors' sites for current details.*

Sources: [Coplay vs Unity MCP](https://www.coplay.dev/blog/comparing-coplay-and-unity-mcp) · [Unity AI](https://unity.com/features/ai) · [MCP for Unity on GitHub](https://github.com/CoplayDev/unity-mcp)

# Unity and AI
Unity uses MCP (Model Context Protocol), an open standard that lets an AI assistant use outside software through a common “plug”. An MCP server is a small program that tells the AI “here are the tools you can use”, and then carries out the AI’s requests. In this case, the MCP for Unity server sits inside Unity. When the AI ask it to read a script, add a component or save the scene, it does that in your Editor. It’s like a USB port for AI: Claude, ChatGPT, Cursor and others can all plug into the same server.

## Installation
MCP for Unity by Coplay.

It works with version Unity 6.3. 
1. You need [uv](https://docs.astral.sh/uv/), which handles the Python 3.10+ server. On a Mac you can install it in Terminal with `brew install uv` or `curl -LsSf https://astral.sh/uv/install.sh | sh`. For PC, see below for the complete install.

2.Add the package to your project. In Unity, open Window → Package Manager → + → Add package from git URL… and paste:
`https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main`

3. Connect it to Claude. In Unity, open Window → MCP for Unity. Make sure the server shows as running (start it if there’s a button), then click Configure All Detected Clients. If Claude Desktop is listed on its own, configure that one. This writes the server entry into Claude Desktop’s config.

4. Restart the Claude desktop app completely (quit and reopen it). It only loads new MCP servers at launch.
Keep Unity open with your project loaded whenever you want me to work in it. The server talks to the live Editor.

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