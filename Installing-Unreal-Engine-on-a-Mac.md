# Installing Unreal Engine on a Mac (Apple Silicon)

Installing Unreal Engine (UE) on a Mac takes two installs: the engine through the Epic Games Launcher, and a version of Xcode that matches the engine. Most failures come from a mismatch between the two. Recommended hardware: Apple Silicon M3 or later, at least 16 GB of memory (32 GB recommended), and about 100 GB of free disk space for the engine, Xcode and a first project. [Source: Epic's macOS requirements](https://dev.epicgames.com/documentation/unreal-engine/macos-development-requirements-for-unreal-engine)

To check your macOS version, open the Apple menu and choose **About This Mac**.

## Before you start

Use **UE 5.8**, the latest stable release.

| UE version | Minimum macOS | Xcode (minimum / recommended) | Note |
| --- | --- | --- | --- |
| 5.8 | Sonoma 14.5 | 26.0 / 26.1.1 | Epic says Xcode 26.4 is not compatible |
| 5.6–5.7 | Sonoma 14.0 | 15.2 / 15.4 or newer | Rejects Xcode SDKs above 26.x |

## Step 1: Install the launcher and the engine

1. Download the Epic Games Launcher from [unrealengine.com](https://www.unrealengine.com/download), open the .dmg and drag the launcher into Applications.
2. Open the launcher and sign in with an Epic Games account (it's free).
3. Go to **Unreal Engine → Library**, click **+** next to *Engine Versions*, choose **5.8.x** (the newest hotfix) and click **Install**.
4. Keep the default location (`/Users/Shared/Epic Games/`). The download takes a while, so plug in your laptop and use a fast connection.
5. If macOS asks to install Rosetta when you first launch the editor, accept. Some helper tools still need it.

## Step 2: Install a compatible Xcode

Install Xcode even if you only plan to use Blueprints. The editor relies on it to compile Metal shaders, and C++ projects need it to build. Don't just take the App Store version: the App Store always gives you the newest Xcode, which is often newer than UE supports.

- **On macOS 26 (Tahoe) or earlier:** download **Xcode 26.1.1** from [xcodereleases.com](https://xcodereleases.com/?scope=release). Unzip it, rename it `Xcode-26.1.1.app` and move it to Applications. Several Xcode versions can sit side by side.
- **On macOS 27:** the Xcode 26 app won't open there, but Unreal can still build with it. Install **Xcode 26.6** next to Xcode 27, select it in Step 3, and build from the UE editor, RunUAT or ushell. Users on the [Unreal forums](https://forums.unrealengine.com/t/ue5-8-unable-to-build-game-on-macos-27/2746676/10) report this also avoids a crash on iOS 27 devices. Because you can't open this Xcode, skip the Settings step in Step 3 and install the Metal toolchain with `xcodebuild -downloadComponent MetalToolchain`.

## Step 3: Point the build tools at that Xcode

Unreal uses whichever Xcode `xcode-select` points to. Open Terminal and run these commands, changing the app name to match your Xcode:

```bash
sudo xcode-select -s /Applications/Xcode-26.1.1.app/Contents/Developer
sudo xcodebuild -license accept
xcodebuild -runFirstLaunch
xcodebuild -version
```

The last command should print the version you selected. Then open that Xcode once, go to **Settings → Components** and install the **Metal Toolchain** if it's listed. Without it, the editor may fail to launch.

## Step 4: Create and test a first project

1. In the launcher, click **Launch** next to UE 5.8. The first start compiles shaders, which can take 10–20 minutes.
2. In the Project Browser, choose a template (for example **Games → Blank**) and set it to **Blueprint**. Pick a folder and name, then click **Create**.
3. When the level opens, press **Play**. If it runs, the install works.
4. To test C++, create a second project set to **C++**. It should compile and open. If it fails, go to Troubleshooting below.

## Troubleshooting

**"Platform Mac is not a valid platform to build"** means UE can't accept your Xcode. To see why, open the build log at `~/Library/Application Support/Epic/UnrealBuildTool/Log.txt` and look for a line like this:

```
Unable to find valid SDK(s) for Mac:
  Found Sdk Version=27.2, MinRequired=15.2.0, MaxRequired=26.9.0.
```

- **The found version is above the maximum:** your Xcode is too new. Install the recommended Xcode and repeat Step 3.
- **The path from `xcode-select -p` ends in `/CommandLineTools`:** UE is looking at the command-line tools, not the full Xcode app. Repeat Step 3.
- **You're on UE 5.8 with Xcode 27 and can't downgrade:** first try Xcode 26.6 as in Step 2. Otherwise you can raise `MaxVersion` in `/Users/Shared/Epic Games/UE_5.8/Engine/Config/Apple/Apple_SDK.json` (for example to `"27.9.0"`). Epic doesn't support this, and builds may still fail later.

**"Xcode Not Found" when the editor launches:** run `sudo xcodebuild -license accept`, then start the editor again.

**Mac game packaging fails with "Failed to finalize the .app with Xcode":** this is a known bug with UE 5.8 on macOS 27 and Xcode 27. The editor and builds for other platforms still work.

## Sources

- [macOS development requirements for Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/macos-development-requirements-for-unreal-engine) (Epic)
- [UE 5.9 Preview announcement](https://forums.unrealengine.com/t/2852840) (Epic forums)
- [UE 5.8.3: Mac game builds fail on macOS 27](https://forums.unrealengine.com/t/ue-5-8-3-build-macos-27-every-mac-game-target-build-fails-at-failed-to-finalize-the-app-with-xcode-because-uba-starts-xcodebuild-with-stdin-closed/2840411) (Epic forums)
- [UE 5.8 on macOS 27](https://forums.unrealengine.com/t/ue5-8-unable-to-build-game-on-macos-27/2746676) (Epic forums)
- [Xcode Not Found fix](https://forums.unrealengine.com/t/fixed-unreal-engine-5-4-4-install-failed-around-70-is-in-fc02-xcode-not-detected-then-crash-on-macbook-air-m1-macos-sequoia/2729988) (Epic forums)

## Unreal MCP

[unreal MCP in Unreal editor](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)
