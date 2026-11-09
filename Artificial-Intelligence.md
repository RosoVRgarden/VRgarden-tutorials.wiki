Install 'UV'

uv is a free tool made by the company Astral that installs and manages Python and Python packages. It’s written in Rust, which makes it much faster than Python’s usual tools. It does several jobs in one program: You don’t install Python separately: you install uv, and uv downloads and manages Python for you. 

On Windows:
1. Install uv. Open PowerShell (Start menu → type “PowerShell”) and run:

`powershell`
`powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`

2. Close PowerShell and open a new window so it picks up the new uv command. Check it worked:
powershell
uv --version

3. Install Python 3.10 or newer:
powershell
uv python install 3.12

For MCP for Unity specifically: step 3 is optional. The server runs through uv, which fetches a suitable Python version automatically the first time. 

After installing uv: restart Unity, open Window → MCP for Unity and click Configure for Claude Desktop (if you use Claude).
Fully quit and reopen the Claude desktop app. If the MCP window still says uv isn’t found, it usually means Unity was opened before uv was installed. Restarting Windows sorts out the PATH.