<p align="center">
  <img src="assets/banner.svg" alt="SeedCrackerPOO Banner" width="100%"/>
</p>

# SeedCrackerPOO

**SeedCrackerPOO** is a client-side Fabric mod ported from [SeedCrackerX](https://github.com/19MisterX98/seedcrackerX) to **Minecraft 26.4**. It collects world generation data (structures, decorators, and biomes) as you explore and cracks the world seed in singleplayer or multiplayer.

---

## Requirements

| Component | Version |
| :--- | :--- |
| **Minecraft** | `26.4` |
| **Fabric Loader** | `>= 0.20.1` |
| **Java** | `25` |
| **Fabric API / Cloth Config** | Bundled inside the `.jar` (optional to install separately) |

---

## Installation

1. Install **Fabric Loader** (`0.20.1+`) for **Minecraft 26.4**.
2. Download `SeedCrackerPOO-2.16.3.jar` from the repository root or releases.
3. Place `SeedCrackerPOO-2.16.3.jar` into your `.minecraft/mods` folder.

---

## What Changed in the 26.4 Port

- **Rendering Pipeline (`NoDepthLayer`)**: Migrated to Minecraft 26.4's `LineRenderPipelineVariant`, `RenderPipelines.lines(...)`, and `RenderSetup.nonOitBuilder(...)`.
- **Render Events (`FinderQueue`)**: Switched to `LevelExtractionEvents.END_EXTRACTION` and `LevelRenderEvents.COLLECT_SUBMITS`.
- **Biome Queries**: Updated all 13 finder classes from removed `Level.getNoiseBiome(...)` to `LevelReader.getBiome(int, int, int)`.
- **Mixins (`ClientLevelMixin`, `ClientPacketListenerMixin`)**: Updated `Level` constructor signature, `getUncachedBiome`, and removed `CommonPlayerSpawnInfo.seed()` usage (which Mojang removed in 26.4; world seed cracking falls back to decorator/biome matching).

---

## Building from Source

```powershell
cd seedcrackerX
.\gradlew.bat build
```

The compiled mod jar is output to `seedcrackerX/build/libs/SeedCrackerPOO-2.16.3.jar`.

---

## Credits

- Original mod by **KaptainWutax** and **19MisterX98** ([19MisterX98/seedcrackerX](https://github.com/19MisterX98/seedcrackerX)).
- Licensed under the **MIT License**.
