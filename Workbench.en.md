# Workbench and Troubleshooting

<p align="center"><a href="Workbench.md">中文</a> · <a href="Workbench.en.md">English</a></p>

## Unified workbench

`/lookdev` or `L` opens AssimpLoader's shared workspace. The first row of tabs selects a mod section:

- **RigWorks** provides the Characters page: character selection, Import avatar and sharing switches.
- **AssimpLoader** provides Models, Edit and Debug. Edit is the shared preview viewport and inspector, and it hosts the `[RigWorks]`-marked Rig, Actions, Equipment and Behavior panels.

An initialised character carries the `[RigWorks]` marker in the workbench and no longer switches to a separate Rig Editor. Ordinary model projects do not show character equipment controls.

## Panel responsibilities

| Panel | Contents |
| --- | --- |
| Characters | merged list of resource-pack profiles and saved local profiles; character selection, import, upload and display switches |
| Rig | humanoid bone mapping, axis correction, action-intent to clip mapping |
| Actions | action layers, timing settings, head aim, action mode |
| Equipment | left/right mounts, grip rules and the Calibrate held items entry |
| Behavior | dedicated action package and Reload avatar sources |

## Commands

```text
/assimploader character
/assimploader character menu
/assimploader character mode vanilla|clips|scripted
/assimploader character profile <resource ID>
/assimploader character enable / disable
/assimploader character reload
/assimploader character contacts on|off
/assimploader character physics on|off
/assimploader character ragdoll on|auto|off
/assimploader character morph <name> <weight>
/assimploader character motion play|pause|resume|stop|seek <seconds>
/assimploader character equipment
```

Profile, enable flag and performance choices are stored under `[character]` in the client TOML. Physics can be turned off independently of the mode.

## Persistence

Workbench project, character configuration and equipment overrides are stored separately:

| Content | Location |
| --- | --- |
| workbench project | `config/assimploader/workbench/<model-name-hash-suffix>/` |
| character configuration | `config/rigworks/characters/<SHA-256 of profile ID>.json` |
| character ID list | `config/rigworks/profiles.json` |
| model mapping | `config/rigworks/assets.json` |
| equipment overrides | `config/rigworks/equipment/<profile namespace>/<profile path>.json` |
| client options | `rigworks-client.toml` |

`Apply` updates the current configuration, `Save` persists it and makes it reopenable, and `Export` packages a re-importable ZIP. The workbench edits the configuration layer and never writes back to the source FBX.

In-game edits to `rigworks-client.toml` go through `RigWorksConfig.update(...)`, which commits a full configuration transaction: it copies and validates the current effective configuration, writes a temporary file in the same directory, replaces the real file, then refreshes the config cache. Changing the upload switch or animation mode does not lose the selected model, contact settings or other options.

## Recommended authoring order

1. Check skeleton, skinning, bind pose, units and facing in the DCC first, so the model deforms correctly on its own.
2. Import into the workbench and confirm scale, sole height, materials and facing.
3. Configure humanoid mapping and any needed axis correction, then use `VANILLA` to check walking, crouching, moving jumps, swimming and held items.
4. Save and reopen to confirm the saved configuration is what loads, then work on left/right equipment mounts.
5. Author a few high-quality actions in the DCC, export and verify the actual clip names, then replace them one by one with `CLIPS` or scripted blending.
6. Use `SCRIPTED` only when special control is needed, keeping a full action baseline and being explicit about which bones each layer affects.
7. Add hand contacts, grounding IK, hair or cloth physics last, and watch performance.
8. For multiplayer, organise the actions into a dedicated package and verify recipient asset parity and actual display.

Each step builds on the previous one being correct. When an arm flips, that points at bone-axis calibration rather than a simultaneous investigation of animation, scripts, IK and physics.

## Common problems

| Symptom | Check first |
| --- | --- |
| only idle, no reaction to input | correct mode; CLIPS has the matching clip; script requests the baseline; preview player instead of the character controller |
| scale changed but the old actions disappeared | saved/applied the full character project; switched profile, mode or script source |
| arm folds backwards, A-pose will not come down | humanoid nodes, bind pose, `nativeRotation` / `referenceRotation`; disable extra IK and physics first |
| legs snap straight during repeated moving jumps | uses real `onGround` / `airPhase`; an old script forcing the airborne pose from a key |
| legs stop when attacking | full-body attack used as the primary clip; upper-body mask includes hips or legs |
| animation stutters from the start | replaying the clip every tick, recreating layers, or recompiling definitions |
| feet slide | clip stride vs movement speed and `timing`; unhandled root-bone translation mixed in |
| weapon sits on the forearm or faces wrong | mount node, independent left/right transforms and the item's own display transform |
| IK flings or cannot reach | bone chain hierarchy, model-space target, units, target distance and bend limits |
| others cannot see the actions | only a local global script installed; server support, sharing switch, dedicated package published, recipient asset parity |
| texture or motion smearing | current Oculus / shader path; do not assume bones or Z-fighting first |
| offline check passes but the game is wrong | matching assets, profile saved, waited for asynchronous import (at least 10 seconds) before concluding |

## Verification labels

Use these when reporting live status:

- `TESTED_OFFLINE` — tool or Java test actually passed
- `TESTED_LIVE` — the specified client's input and visual steps actually passed
- `UNVERIFIED_LIVE` — not yet verified in game
- `BLOCKED` — concrete error with log evidence

A report that never launched a client cannot claim the player action loop is complete.

## Reference

- [Getting Started](Getting-Started.en.md)
- [Avatar Packages](Avatar-Packages.en.md)
- [Multiplayer Sync](Multiplayer-Sync.en.md)
- [Scripting](Scripting.en.md)
