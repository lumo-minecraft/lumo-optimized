<p align="center">
  <img src=".github/assets/lumo-logo.png" alt="Lumo logo" width="128">
</p>

# Lumo Optimized

[![Build Status](https://github.com/lumo-minecraft/lumo-optimized/workflows/Build%20Modpack/badge.svg)](https://github.com/lumo-minecraft/lumo-optimized/actions)
[![Latest Release](https://img.shields.io/github/v/release/lumo-minecraft/lumo-optimized)](https://github.com/lumo-minecraft/lumo-optimized/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/lumo-minecraft/lumo-optimized/total)](https://github.com/lumo-minecraft/lumo-optimized/releases)
[![License](https://img.shields.io/github/license/lumo-minecraft/lumo-optimized)](LICENSE)
[![Minecraft](https://img.shields.io/badge/Minecraft-26.2-brightgreen)](https://www.minecraft.net/)
[![Fabric](https://img.shields.io/badge/Mod%20Loader-Fabric-dbd0b4)](https://fabricmc.net/)

A performance-focused Fabric modpack optimized for low-end devices, integrated graphics, and older hardware. Maximum performance with carefully selected mods.

**Built for Minecraft 26.2** with Fabric Loader 0.20.1 and Java 25.

**[View Full Documentation](https://lumo-minecraft.github.io/lumo-optimized/)**

## Features

- **Optimized for Low-End Hardware**: Integrated GPU, <8GB RAM
- **Performance Defaults**: Render distance 8, 60 FPS cap with VSync, reduced particles, 15 FPS when the window is unfocused
- **Distant Horizons LODs**: See far beyond your render distance (128-chunk LOD radius by default)
- **Optional Shaders**: Iris with Complementary Unbound included, off by default (press **K** to toggle)
- **Essential QoL Mods**: Minimap, inventory sorting, backpacks, voice chat, and more
- **Your Settings Stay Yours**: Config Manager only fills in configs you don't have yet

## Installation

### Prism Launcher (Recommended)

1. Download the latest `.mrpack` file from [Releases](../../releases)
2. Open Prism Launcher
3. Click **Add Instance** → **Import from zip**
4. Select the downloaded `.mrpack` file
5. Click **OK** to install

### Modrinth App

1. Download the latest `.mrpack` file from [Releases](../../releases)
2. Open Modrinth App
3. Drag and drop the `.mrpack` file into the app
4. OR click **Create Profile** → **From File** and select the `.mrpack`

### CurseForge Launcher

1. Download the latest `-curseforge.zip` file from [Releases](../../releases)
2. Open CurseForge launcher
3. Go to **Create Custom Profile**
4. Click **Import** and select the downloaded zip file

## Building from Source

Requires [packwiz](https://packwiz.infra.link/) to be installed.

```bash
# Export for Modrinth/Prism (.mrpack)
make modrinth

# Export for CurseForge (.zip)
make curseforge

# Export all formats
make all

# Update all mods to latest versions
make update

# List all mods
make list
```

## Releasing

Releases are managed by Release Please from conventional commits on `main`.

The `Release Creator` workflow runs daily and can also be started manually. It checks Modrinth and Fabric metadata, applies available updates, validates compatibility, builds both pack exports, smoke-tests the archives, and maintains a single `automation/release-candidate` pull request. That fixed branch prevents the duplicate daily PR pile-up.

1. Merge the release-candidate PR after review. Its commit uses `fix(deps): ...`, so Release Please includes it in the next patch release.
2. Release Please opens or updates a release PR with the changelog and version bumps for `pack.toml` and `package.json`.
3. Merge the Release Please PR. The workflow creates the GitHub release, builds the Modrinth and CurseForge exports, smoke-tests both files, and uploads them to the release.

For fully automatic releases, set repository variables `RELEASE_CREATOR_AUTO_MERGE=true` and `RELEASE_CREATOR_AUTO_RELEASE=true`. With both enabled, GitHub auto-merges the release-candidate PR after checks pass, then auto-merges the Release Please PR, which creates the release and uploads artifacts.

The release creator uses GitHub's API with the default `GITHUB_TOKEN` to create verified bot commits, so no signing key secret is required. Because `GITHUB_TOKEN` events do not trigger the normal PR workflow cascade, the release creator explicitly dispatches the build and validation workflows for the generated candidate branch before enabling auto-merge.

Add a `RELEASE_PLEASE_TOKEN` repository secret only if release PRs need normal CI runs triggered from bot-created branches.

## Mod List

### Performance

- Sodium - Modern rendering engine
- Lithium - Game logic optimizations
- FerriteCore - Memory usage optimizations
- ModernFix-mVUS - Fixes and optimizations for load times and memory
- ImmediatelyFast - Immediate mode rendering optimizations
- Better Block Entities - Faster block entity rendering
- Entity Culling - Skip rendering entities that aren't visible
- More Culling - Additional culling optimizations
- Dynamic FPS - Reduce FPS when the game is in the background
- Language Reload - Faster language loading
- Remove Reloading Screen - Load resource packs in the background
- FastQuit - Return to the title screen while the world saves
- Ixeris - Buffered raw input and threaded event polling

### Visual Enhancements

- Distant Horizons - Level of Detail (LOD) terrain far beyond your render distance
- Iris Shaders - Shader support (includes Complementary Unbound, off by default)
- LambDynamicLights - Dynamic lighting from held and dropped light sources
- Continuity - Connected textures
- BetterGrassify - Better grass rendering
- Sodium Shadowy Path Blocks - Vanilla-like smooth lighting on non-full blocks
- Entity Model Features / Entity Texture Features - Custom entity models and textures
- OptiGUI - Custom GUI textures
- Puzzle - OptiFine-alternative resource pack features
- Polytone - Resource pack colormaps, block colors and sounds
- Skyboxify - OptiFine-format custom skies
- Animatica Refabricated - OptiFine-format animated textures
- Cape Provider - Capes from various providers

### Quality of Life

- Mod Menu - In-game mod configuration
- Sodium Extra - Additional Sodium options
- Reese's Sodium Options - Better options menu
- Xaero's Minimap - In-game minimap with waypoints
- Inventory Profiles Next - Inventory sorting
- Nature's Compass - Find biomes easily
- Controlify - Controller support
- Zoomify - Zoom functionality
- Better Mount HUD - Improved HUD while riding
- Smooth Scrolling - Smooth scrolling in menus, chat and hotbar
- Cubes Without Borders - Borderless fullscreen window
- Paginated Advancements - Better advancements screen
- More Chat History - Longer chat history
- Renice Shot - High-resolution screenshots (F9 takes a 4K screenshot)
- Main Menu Credits - Information on the title screen
- Debugify - Fixes vanilla bugs

### Utility

- Simple Voice Chat - Proximity voice chat
- e4mc - Open a LAN world to anyone, anywhere
- Traveler's Backpack - Extra storage
- WorldEdit CUI - WorldEdit visualization
- No Chat Reports - Disable chat reporting
- CraftPresence - Discord Rich Presence
- Crash Assistant - Better crash reports
- Config Manager - Ships the pack's default configs without overwriting yours

### Libraries

- Fabric API, Fabric Language Kotlin, Cloth Config API, YetAnotherConfigLib, libIPN, UniLib, Forge Config API Port, Text Placeholder API

### Resource Packs (Included)

- Better Leaves
- Fresh Animations
- Low On Fire
- Continuity's built-in connected textures packs

### Shaders (Included)

- Complementary Shaders - Unbound r5.10.1 (disabled by default, press **K** to toggle)

## Requirements

- Minecraft 26.2 (only 26.2 is supported)
- Fabric Loader 0.20.1
- Java 25 (Prism Launcher and the Modrinth App download it automatically)
- Memory: 4 GB recommended, 6 GB with Distant Horizons on a large view distance

## License

This modpack configuration is provided as-is. Individual mods retain their own licenses.
