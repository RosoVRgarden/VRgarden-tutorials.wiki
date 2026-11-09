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