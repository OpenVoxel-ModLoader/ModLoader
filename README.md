# OpenVoxel ModLoader

[English](#english) · [Español](#español)

## English

A mod system for [OpenVoxel](https://open-voxel.net) that never modifies the game: the client
loader is a Java agent injected into the **official launcher**, and the server side runs the game's
own server headless with a core plugin. Current release: **ModLoader 1.2.0-pre1 for game
`0.0.8-Debug`** (servers and clients must run the same game build).

| Repository | What | Release file |
|------------|------|--------------|
| [ModLoader-Client](https://github.com/OpenVoxel-ModLoader/ModLoader-Client) | Client loader: Minecraft-style UI, Creative/Survival, crafting, chests, skins, chat, controls, resource packs, languages, mod API. | `ModLoader-v1.2.0-pre1-vgame-0.0.8-client.jar` |
| [ModLoader-Server](https://github.com/OpenVoxel-ModLoader/ModLoader-Server) | Dedicated server for 0.0.8-Debug (headless `GameServer` boot) + core plugin + plugin API, start scripts with an interactive console. | `ModLoader-v1.2.0-pre1-vgame-0.0.8-Debug-server.jar` |
| [ModLoader-ModsExamples](https://github.com/OpenVoxel-ModLoader/ModLoader-ModsExamples) | Example client mods (hello, HUD clock, block counter). | `hello-mod.jar`, `hud-clock.jar`, `block-counter.jar` |
| [ModLoader-Server-Example](https://github.com/OpenVoxel-ModLoader/ModLoader-Server-Example) | Example server plugin (Hunger Games mini-game using the ModLoader API). | `HungerGames.jar` |
| [openvoxel-modloader.github.io](https://github.com/OpenVoxel-ModLoader/openvoxel-modloader.github.io) | Docs & tutorials site (EN/ES): https://openvoxel-modloader.github.io/ | — |

## Quick start

**Client**

1. Download the client jar from the ModLoader-Client releases into `ModLoader-Client/dist/`
   (or clone and build with `./gradlew jar`).
2. Put the `ModLoader-Client` folder next to `OpenVoxelLauncher.exe` (or set `OPENVOXEL_HOME`).
3. Run `launch.bat` / `launch.ps1` (Windows) or `./launch.sh` (Linux); in the launcher select
   version **0.0.8-Debug** and press PLAY.
4. Drop mods into `ModLoader-Client/instance/mods`. Settings: `instance/config/user-config.properties`.

**Server** (game 0.0.8-Debug has no server jar of its own; ModLoader-Server provides the boot)

1. Use the game jar the launcher downloaded (`Game/versions/0.0.8-Debug/openvoxel-0.0.8-Debug.jar`,
   found automatically inside the launcher folder) or copy it to `ModLoader-Server/server/openvoxel.jar`.
2. Download the server jar into `ModLoader-Server/dist/` (or it is built on first start), put plugins into `mods/`.
3. Run `start.bat` / `start.ps1` (Windows) or `./start.sh` (Linux/macOS); the window is a console
   (`help`, `say`, `players`, `save`, `stop`). Options: `--port`, `--world`, `--seed`, `--online-mode`.
   Or `java -jar ModLoader-v1.2.0-pre1-vgame-0.0.8-Debug-server.jar --help`.

`scripts/setup.bat` / `scripts/setup.sh` clone every repository side by side.

## How it works

- `ModLoader-Client`: `Agent` registers an ASM `Transformer` that renames selected engine
  methods to `name$orig` in memory and routes them through `Hooks`; UI, survival, items,
  crafting, tiles (crafting table / chest / bed), skins, chat, keybinds, lighting and audio hang
  off the per-frame hook. Mods implement `ClientMod` and get a `ModContext`.
- `ModLoader-Server`: `ServerBoot` starts the game's `GameServer` without a window (world folder,
  port, online mode, autosave, clean shutdown) and loads `plugins/`; plugin `ModLoader` adds the
  console, permissions/OP, game modes, warps, whitelist, tab list, MOTD, native ModLoader items
  (tools, armor, food... registered as real game items and synced to every client) and a helper
  API for plugins (`com.happyuky7.openvoxelmoding.server.api`: command builder with Tab completion,
  `ModItems`, `Tasks`, `Configs`, titles/sidebar, `PlayerMeleeEvent`, `ModdedClientJoinEvent`).
- The game JAR is compile-time only (`OPENVOXEL_GAME_JAR`) and is fetched from open-voxel.net in
  CI; it is never redistributed or modified.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [CHANGELOG.md](CHANGELOG.md).

## Español

Sistema de mods para [OpenVoxel](https://open-voxel.net) que nunca modifica el juego: el cliente es
un agente Java inyectado en el **launcher oficial** y el servidor ejecuta el servidor propio del
juego sin ventana, con un plugin núcleo. Versión actual: **ModLoader 1.2.0-pre1 para el juego
`0.0.8-Debug`** (servidor y clientes deben usar la misma build).

**Servidor:** el juego 0.0.8-Debug ya no trae jar de servidor; ModLoader-Server lo arranca
(`ServerBoot`) con el jar del juego del launcher (`Game/versions/0.0.8-Debug/`, o
`ModLoader-Server/server/openvoxel.jar`). Ejecuta `start.bat` / `start.ps1` (Windows) o
`./start.sh` (Linux/macOS); opciones `--port`, `--world`, `--seed`, `--online-mode`. Los plugins
van en `mods/` o `plugins/`; la API para plugins (`com.happyuky7.openvoxelmoding.server.api`) añade
comandos con autocompletado, ítems nativos (`ModItems`), temporizadores, configuración, títulos y
sidebar. Ejemplo: [ModLoader-Server-Example](https://github.com/OpenVoxel-ModLoader/ModLoader-Server-Example).

**Cliente:** pon la carpeta `ModLoader-Client` junto a `OpenVoxelLauncher.exe`, ejecuta
`launch.bat` / `launch.ps1` / `./launch.sh` y elige la versión **0.0.8-Debug**. Mods en
`ModLoader-Client/instance/mods`.

`scripts/setup.bat` / `scripts/setup.sh` clonan todos los repositorios. Ver
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) y [CHANGELOG.md](CHANGELOG.md).
