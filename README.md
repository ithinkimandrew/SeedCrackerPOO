<p align="center">
  <img src="assets/banner.svg" alt="SeedCrackerPOO Banner" width="100%"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Minecraft-26.4-38bdf8?style=for-the-badge" alt="Minecraft 26.4"/>
  <img src="https://img.shields.io/badge/Fabric_Loader-0.20.1+-818cf8?style=for-the-badge" alt="Fabric Loader 0.20.1+"/>
  <img src="https://img.shields.io/badge/Fabric_API-0.169.4%2B26.4-6366f1?style=for-the-badge" alt="Fabric API"/>
  <img src="https://img.shields.io/badge/Java-25-10b981?style=for-the-badge" alt="Java 25"/>
  <img src="https://img.shields.io/badge/License-MIT-94a3b8?style=for-the-badge" alt="MIT License"/>
</p>

**SeedCrackerPOO** is a client-side Fabric mod ported from [SeedCrackerX](https://github.com/19MisterX98/seedcrackerX) to **Minecraft 26.4**. It passively scans loaded chunks for world generation features (structures, decorators, and biomes) and cracks the world seed in singleplayer or multiplayer. 3701101294055835689


---

<p>
  <img src="assets/headers/requirements.svg" alt="Requirements" width="600"/>
</p>

| Component | Version | Notes |
| :--- | :--- | :--- |
| **Minecraft** | `26.4` | Target client version (`>=26.4 <26.5`) |
| **Fabric Loader** | `>= 0.20.1` | Required mod loader |
| **Java** | `25` | Built and tested against Temurin JDK 25 |
| **Fabric API** | `0.169.4+26.4` | Required modules are bundled via Jar-in-Jar |
| **Cloth Config** | `26.4.173` | Bundled via Jar-in-Jar for the config GUI |

---

<p>
  <img src="assets/headers/installation.svg" alt="Installation" width="600"/>
</p>

1. Install **Fabric Loader** (`0.20.1` or newer) for **Minecraft 26.4**.
2. Download [`SeedCrackerPOO-2.16.3.jar`](SeedCrackerPOO-2.16.3.jar) from the repository root.
3. Place `SeedCrackerPOO-2.16.3.jar` into your `.minecraft/mods` directory.
4. Launch Minecraft `26.4` with Fabric.

---

<p>
  <img src="assets/headers/usage.svg" alt="How to Use" width="600"/>
</p>

### Passive Seed Cracking

1. Join a singleplayer or multiplayer world in Minecraft `26.4`. SeedCrackerPOO starts scanning loaded chunks automatically while active.
2. Explore the world until the mod detects enough structures (such as desert temples, jungle temples, buried treasures, witch huts, ocean monuments, shipwrecks, igloos, pillager outposts, end cities, or trial chambers) and decorators (dungeons, desert wells, emerald ores, end pillars, end gateways, warped fungi).
3. Detected features are outlined in-world. Once enough structure bits are collected, the cracker automatically computes candidate structure seeds and narrows them down to the world seed using decorator/biome data.
4. Note for **26.4**: because Minecraft `26.4` no longer sends a hashed biome seed in `CommonPlayerSpawnInfo`, you may need to collect a few extra biomes (enable the Biome finder in the GUI if needed) or decorators after structure seeds are found.

### Commands

All commands use the `/seedcracker` prefix:

| Command | Description |
| :--- | :--- |
| `/seedcracker gui` | Opens the Cloth Config settings and seed info screen |
| `/seedcracker cracker <ON\|OFF>` | Enables or disables passive chunk scanning |
| `/seedcracker render outlines <OFF\|ON\|XRAY>` | Controls how detected feature outlines are rendered |
| `/seedcracker finder ...` | Toggles individual structure, decorator, or biome finders |
| `/seedcracker data bits` | Shows how many structure bits have been collected |
| `/seedcracker data restore` | Restores saved structures from a previous session on the same server/world |
| `/seedcracker data clear` | Clears all collected seed and structure data |
| `/seedcracker version <version>` | Sets the target Minecraft version for seedfinding |
| `/seedcracker database` | Opens the community seed database |

---

<p>
  <img src="assets/headers/changes.svg" alt="Minecraft 26.4 Port Changes" width="600"/>
</p>

### 1. Toolchain & Dependency Upgrades
- Upgraded **Gradle** wrapper from `9.6.0` to `9.9.0` and **Fabric Loom** from `1.17-SNAPSHOT` to `1.20.2`.
- Updated `minecraft_version` to `26.4`, `loader_version` to `0.20.1`, `fabric_api_version` to `0.169.4+26.4`, and `cloth_config_version` to `26.4.173`.
- Maintained **Java 25** source/target compatibility.

### 2. Rendering Pipeline (`NoDepthLayer`)
- Minecraft 26.4 removed `RenderPipelines.register`, `OitPipelineSet`, and `com.mojang.renderpearl.api.pipeline.RenderPipeline`.
- Migrated `NoDepthLayer` to use `com.mojang.renderpearl.api.pipeline.ColorTargetState`, `DepthStencilState(CompareOp.ALWAYS_PASS, true)`, `LineRenderPipelineVariant`, `RenderPipelines.lines(new RenderPipelines.LinesParameters(...))`, and `RenderSetup.nonOitBuilder(...)` so ESP/outline cuboids continue rendering through blocks.

### 3. Fabric Level Render Events (`FinderQueue`)
- Migrated `LevelRenderEvents.END_EXTRACTION` to `LevelExtractionEvents.END_EXTRACTION`.
- Migrated `LevelRenderEvents.END_MAIN` (whose `LevelRenderPassRenderContext` no longer exposes `submitNodeCollector()` or `poseStack()`) to `LevelRenderEvents.COLLECT_SUBMITS` (`LevelSubmitContext`).

### 4. Biome Lookups Across All 13 Finders
- Minecraft 26.4 removed `Level.getNoiseBiome(int, int, int)` (which took quart coordinates).
- Updated all 13 finder classes (`BiomeFinder`, `DesertWellFinder`, `DungeonFinder`, `EndGatewayFinder`, `WarpedFungusFinder`, `EmeraldOreFinder`, `AbstractTempleFinder`, `BuriedTreasureFinder`, `EndCityFinder`, `MonumentFinder`, `OutpostFinder`, `ShipwreckFinder`, and `TrialChambersFinder`) to call `LevelReader.getBiome(int, int, int)` using equivalent block coordinates (`chunkPos.getMiddleBlockX()`, `chunkPos.getMiddleBlockZ()`, and `0` / `256` for Y), while preserving quart coordinates for SeedFinding's `BiomeData`.

### 5. ClientLevel & Network Packet Mixins (`ClientLevelMixin`, `ClientPacketListenerMixin`, `Database`)
- **Level Constructor**: Updated `ClientLevelMixin`'s `super(...)` call to match Minecraft 26.4's 6-argument `Level` constructor (Mojang removed `debugWorld` and `biomeAccess`).
- **Uncached Biome Hook**: Updated the `@Inject` target from `getUncachedNoiseBiome` to `getUncachedBiome` so unloaded chunks still return `Biomes.THE_VOID` instead of `Biomes.PLAINS`.
- **Hashed Seed Removal in 26.4**: Minecraft 26.4 removed `seed` from `CommonPlayerSpawnInfo` (the server no longer sends a hashed biome seed to clients on login/respawn). `ClientPacketListenerMixin` now reloads finder height limits without querying `seed()`, `Database.getSeed` safely accepts a nullable `Long hashedSeed` for connection-based lookups, and `TimeMachine` automatically cracks world seeds using decorator and biome data.

### 6. Mod Rebranding (`SeedCrackerPOO`)
- Updated mod ID (`seedcrackerpoo`), display name (`SeedCrackerPOO`), `fabric.mod.json` metadata (`>=26.4 <26.5`), `seedcrackerpoo.aw`, `assets/seedcrackerpoo/`, and all language files (`en_us`, `hi_in`, `ru_ru`, `tr_tr`, `zh_cn`).
- Updated `SeedCracker.java` to load both `"seedcrackerpoo"` and `"seedcrackerx"` API entrypoints for backward compatibility with addons.

---

<p>
  <img src="assets/headers/building.svg" alt="Building from Source" width="600"/>
</p>

Requires **JDK 25** (`JAVA_HOME` pointing to Java 25).

```powershell
cd seedcrackerX
.\gradlew.bat build --no-daemon
```

The compiled Fabric mod `.jar` is generated at `seedcrackerX/build/libs/SeedCrackerPOO-2.16.3.jar`.

---

<p>
  <img src="assets/headers/contributors.svg" alt="Contributors" width="600"/>
</p>

- **KaptainWutax** — Original SeedCracker author and SeedFinding libraries
- **19MisterX98** — SeedCrackerX maintainer
- **ithinkimandrew** — SeedCrackerPOO project maintainer
- **Antigravity** — Minecraft 26.4 Fabric port, rendering/mixin/biome migrations, and build verification

---

<p>
  <img src="assets/headers/license.svg" alt="License" width="600"/>
</p>

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
