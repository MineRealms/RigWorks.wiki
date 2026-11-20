# Getting Started

<p align="center"><a href="Getting-Started.md">中文</a> · <a href="Getting-Started.en.md">English</a></p>

## Installing

Forge 1.20.1 uses Java 17 and NeoForge 1.21.1 uses Java 21. Put matching RigWorks and AssimpLoader JARs on the client, for example `rigworks-1.20.1-1.0.0-forge.jar` with `assimploader-1.20.1-1.0.0-forge.jar`, or `rigworks-1.21.1-1.0.0-neoforge.jar` with `assimploader-1.21.1-1.0.0-neoforge.jar`.

KubeJS / Rhino / Architectury are only needed for optional scripting; the built-in vanilla actions require no script. Multiplayer sharing needs RigWorks on the server too, and recipients must already have the same assets — the protocol does not download FBX or textures.

## Importing a character

1. Press `L` in a world or run `/lookdev` to open the workspace.
2. Go to `RigWorks > Characters > Import avatar` and pick an FBX / GLB or a character ZIP through the native OS file chooser. No manual path entry.
3. AssimpLoader's ordinary **Import** only creates a generic asset; it will not turn a rigged model into a character. Only RigWorks' Import avatar establishes a character profile and the `[RigWorks]` editing capability.

## Calibrating

An imported character carries the `[RigWorks]` marker and unlocks the Rig, Actions, Equipment and Behavior panels. Calibration happens in the shared `AssimpLoader > Edit` inspector:

- scale, root transform and facing
- humanoid bone mapping (which bone is the hand, which is the leg)
- any necessary axis correction
- action-intent to FBX clip mapping

Start in **Vanilla** mode to check vanilla action mapping. Use intent mapping when you already have baked clips, and switch to **Scripted** for script policy.

## Apply and save

| Action | Behaviour |
| --- | --- |
| **Apply** | hands the current configuration to the local runtime; not an acknowledgement from the server |
| **Save** | persists the project and the full character configuration, then applies; reopenable later |
| **Export** | produces a complete ZIP with assets and dedicated scripts; reimport it through Import |

The workbench edits the configuration layer and never writes back to the source FBX. Keyframes, skeleton and weights are still edited in the modelling package.

## Equipment calibration

When held items sit wrong, use `[RigWorks] Equipment > Calibrate held items` or press `Ctrl+H` to enter the in-world equipment transform workbench and calibrate each hand separately. See [Equipment](Equipment.en.md).

## Dedicated script folder

A newly created character's behavior sources are placed in `kubejs/rigworks/<avatar>/`, with subdirectory support. Save / Apply / Export read and validate the latest sources asynchronously first; a failure blocks the operation and keeps the last valid version.

Legacy global KubeJS controllers keep working, but they are not converted into distributable dedicated scripts automatically.

## Building from source

```powershell
git clone --recurse-submodules https://github.com/MineRealms/RigWorks.git
cd RigWorks
.\gradlew.bat buildAndCollect --console=plain
.\gradlew.bat :1.21.1-neoforge:runClient -PwithKubeJS --console=plain
```

More flags and test entry points are in the repository's `docs/guides/DEVELOPMENT.md`.
