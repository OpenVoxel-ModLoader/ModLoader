# Change log

## 2026-12-16 — OpenVoxel ModLoader 1.3.0 (client + server, stable, game 0.0.9-Debug)

First release for game **0.0.9-Debug**. It does not work with 0.0.8-Debug: use 1.2.1 there.

**EN**

- **Item drops are visible.** The ModLoader's OpenGL drawing no longer upsets the game's state cache, so the
  game's own dropped items (vanilla and mod items) show on the ground. Server drops work again: on 0.0.9 the
  ModLoader could not reach the game's server, which also broke chest windows and the cursor stack.
- **Mobs and the hand keep rendering behind the pause menu and inventories.** The empty hand is a normal arm
  instead of the game's debug skin, and held items have some thickness.
- **New inventories, in the game's style.** Survival: player preview, armor, hand crafting, storage and
  hotbar. Creative: 8 tabs, search and every item, including mod items (armor in the Combat tab), plus the
  armor slots. Hearts and hunger are hidden in Creative and switch live with `/gamemode`.
- **Full mouse handling** in every inventory: pick up and place, swap, merge, drag to spread (left splits
  evenly, right places one each), right-click half or one, shift-click quick move, double-click collect,
  number keys, Q / Ctrl+Q, and clicking outside to drop. All server-authoritative.
- **Armor**: the game has no armor slots, so the ModLoader server keeps armor per world.
- **New crafting screen, our own design** (no 3x3 grid): categories, search, one card per recipe with
  have/need counts, buttons for 1, x5 and All, a short crafting queue with progress, and recipes that are
  discovered as you collect their ingredients (saved per world). Stations still apply (crafting table).
- **ModLoader protocol v2**: client and server exchange a protocol version and feature flags at join
  (`inv.drag`, `inv.collect`, `inv.pick`, `armor`, `craft.v2`). On a server without ModLoader, or with 1.2,
  the client falls back to the game's own slot clicks and hides what that server can't do. Documented in the
  Javadoc (`net` packages).
- **Menus and Options** use the game's colours, buttons and logo; Options has categories (video, audio,
  gameplay, appearance, controls).
- Uses the game's new SoundEngine for block and UI sounds when present, and follows the game's own game modes.
- A missing item icon no longer crashes the game (placeholder, logged once). 0.0.9 registers `potion` without
  its texture, so it is hidden from the creative list.
- New testing options: `-Dml.debuginv=<steps>` (simulated mouse), `-Dml.icontest=true` (draws every creative
  icon once), `-Dml.debugdrops=true`.

**ES**

- **Los ítems tirados se ven.** El dibujo OpenGL del ModLoader ya no desordena la caché de estado del juego, así
  que los ítems tirados del propio juego (vanilla y de mods) aparecen en el suelo. Los drops del servidor vuelven a
  funcionar: en 0.0.9 el ModLoader no encontraba el servidor del juego, y eso rompía también los cofres y el ítem
  del cursor.
- **Los mobs y la mano se siguen viendo detrás del menú de pausa y de los inventarios.** La mano vacía es un brazo
  normal en vez de la skin de depuración del juego, y los ítems en la mano tienen grosor.
- **Inventarios nuevos, con el estilo del juego.** Supervivencia: jugador, armadura, crafteo a mano, almacén y
  hotbar. Creativo: 8 pestañas, búsqueda y todos los ítems, también los de mods (la armadura en la pestaña Combat),
  más las casillas de armadura. Los corazones y el hambre se ocultan en creativo y cambian al momento con
  `/gamemode`.
- **Manejo completo con el ratón** en todos los inventarios: coger y colocar, intercambiar, juntar, arrastrar
  para repartir (izquierdo reparte a partes iguales, derecho deja uno en cada casilla), clic derecho para la mitad
  o uno, Shift+clic para mover rápido, doble clic para juntar, teclas numéricas, Q / Ctrl+Q y clic fuera para
  tirar. Todo lo valida el servidor.
- **Armadura**: el juego no tiene casillas de armadura, así que la guarda el servidor del ModLoader por mundo.
- **Pantalla de crafteo nueva, con diseño propio** (sin cuadrícula 3x3): categorías, búsqueda, una tarjeta por
  receta con lo que tienes y lo que necesitas, botones 1, x5 y Todo, una cola corta con progreso, y recetas que se
  descubren al recoger sus ingredientes (guardadas por mundo). Las estaciones siguen contando (mesa de crafteo).
- **Protocolo ModLoader v2**: al entrar, cliente y servidor intercambian versión de protocolo y funciones
  (`inv.drag`, `inv.collect`, `inv.pick`, `armor`, `craft.v2`). En un servidor sin ModLoader, o con 1.2, el
  cliente usa los clics nativos del juego y oculta lo que ese servidor no puede hacer. Documentado en el Javadoc
  (paquetes `net`).
- **Menús y Opciones** con los colores, botones y logo del juego; Opciones por categorías (vídeo, audio,
  jugabilidad, apariencia, controles).
- Usa el nuevo SoundEngine del juego para los sonidos de bloques e interfaz cuando existe, y sigue los modos de
  juego del propio juego.
- Un icono de ítem que falta ya no cierra el juego (icono de reemplazo, avisado una vez). La 0.0.9 registra
  `potion` sin su textura, así que se oculta del creativo.
- Opciones nuevas para pruebas: `-Dml.debuginv=<pasos>` (ratón simulado), `-Dml.icontest=true` (dibuja una vez
  todos los iconos del creativo), `-Dml.debugdrops=true`.

## 2026-12-14 — OpenVoxel ModLoader 1.2.1 (client + server, stable, game 0.0.8-Debug of 2026-12-14)

The game published a new **0.0.8-Debug** build on 2026-12-14 under the same version name. 1.2.0 was made for
the previous build and does not work with the new one (invisible terrain, server mods fail to load). 1.2.1 is
the same release ported to the new build. Use 1.2.1 with the current 0.0.8-Debug; 1.2.0 only works with the
October build.

**EN**

- Terrain is visible again: the game now builds chunks in a packed format (texture array, chunk offset), and
  the ModLoader's fog and light shader has a version for it.
- ModLoader blocks (crafting table, chest, bed, planks...) have layers in the game's block texture array, so
  they no longer show up black.
- Plugin API: the game moved it from `net.openvoxel.server.plugin` to `net.openvoxel.server.api`, and
  `Player`, `PluginManager` and `CommandManager` are interfaces now. ModLoader-Server, the singleplayer
  server mods and the HungerGames example are updated. **Server plugins must be recompiled** against the new
  game jar with the new package names.
- The game's OpenGL state cache is kept in sync (shader and texture bindings), which could also hide the
  terrain.
- New mod-testing option: `-Dml.autojoin=<host>[:port]` joins a server at launch.

**ES**

- El terreno vuelve a verse: el juego ahora guarda los chunks en un formato empaquetado (array de texturas,
  offset de chunk), y el shader de niebla y luz del ModLoader tiene una versión para él.
- Los bloques del ModLoader (mesa de crafteo, cofre, cama, tablones...) tienen su capa en el array de texturas
  del juego, así que ya no salen negros.
- API de plugins: el juego la movió de `net.openvoxel.server.plugin` a `net.openvoxel.server.api`, y `Player`,
  `PluginManager` y `CommandManager` ahora son interfaces. ModLoader-Server, los mods de servidor en un jugador y
  el ejemplo HungerGames están actualizados. **Los plugins de servidor hay que recompilarlos** contra el jar
  nuevo del juego con los paquetes nuevos.
- La caché de estado OpenGL del juego se mantiene sincronizada (shader y texturas), algo que también podía
  ocultar el terreno.
- Nueva opción para probar mods: `-Dml.autojoin=<host>[:puerto]` entra a un servidor al arrancar.

## 2026-12-14 — OpenVoxel ModLoader 1.2.0 (client + server, stable, game 0.0.8-Debug)

First stable release for game 0.0.8-Debug. It contains everything in 1.2.0-pre1 (below) plus:

**EN — client**

- Options now include the game's own settings: **Game renderer** (OpenGL / Vulkan, applies on restart) and
  **Game settings...**, which opens the game's settings screen (its key binds, volume, render distance).
- No more crash when the game is set to Vulkan: the ModLoader draws with OpenGL, so it starts the game on
  OpenGL and keeps your Vulkan choice for when you play without mods. VSync is only set when there is an
  OpenGL context (it used to log `GLFW_NO_CURRENT_CONTEXT`).
- Mobs, dropped items and the item in your hand are drawn in first person again (they only showed with F5:
  the game leaves its UI shader bound after drawing the crosshair).
- `ModContext.giveItem` asks the server (`/give`, with its permission and cheat checks) instead of the old
  client inventory, which no longer exists. `ModContext.registerRecipe` is deprecated: crafting runs on the
  server, use `CraftingRecipes` in a server plugin.
- Full Javadoc: every package, the mod API first, with an overview and an example
  (<https://openvoxel-modloader.github.io/javadoc/client/index.html>).

**EN — server**

- `CraftingRecipes` plugin API: `shaped(result, count, pattern, keys...)`, `remove(id)`, `ids()`; online
  ModLoader clients get the new list right away.
- Full Javadoc: every package, the plugin API first, with an overview and an example
  (<https://openvoxel-modloader.github.io/javadoc/server/index.html>).

**Both**

- Release zips are built with `tar`, so the `logs`, `mods` and `plugins` folders unzip as folders on Linux
  (the 1.2.0-pre1 zips had backslashes in their entry names).

**ES — cliente**

- Las opciones incluyen los ajustes propios del juego: **Renderizador del juego** (OpenGL / Vulkan, se aplica
  al reiniciar) y **Ajustes del juego...**, que abre la pantalla de ajustes del juego (teclas, volumen,
  distancia de renderizado).
- Ya no crashea si el juego está en Vulkan: el ModLoader dibuja con OpenGL, así que arranca el juego en OpenGL
  y guarda tu elección de Vulkan para cuando juegues sin mods. El VSync solo se aplica si hay contexto OpenGL
  (antes salía `GLFW_NO_CURRENT_CONTEXT`).
- Los mobs, los ítems en el suelo y el ítem en la mano vuelven a verse en primera persona (solo salían con
  F5: el juego deja activo su shader de interfaz después de dibujar la mira).
- `ModContext.giveItem` se lo pide al servidor (`/give`, con sus permisos y trucos) en vez de al inventario
  antiguo del cliente, que ya no existe. `ModContext.registerRecipe` queda obsoleto: el crafteo es del
  servidor, usa `CraftingRecipes` en un plugin de servidor.
- Javadoc completo: todos los paquetes, primero la API de mods, con portada y ejemplo.

**ES — servidor**

- API `CraftingRecipes` para plugins: `shaped(resultado, cantidad, patrón, claves...)`, `remove(id)`,
  `ids()`; los clientes ModLoader conectados reciben la lista nueva al momento.
- Javadoc completo: todos los paquetes, primero la API de plugins, con portada y ejemplo.

**Ambos**

- Los zip se generan con `tar`, así que `logs`, `mods` y `plugins` se descomprimen como carpetas en Linux
  (los zip de 1.2.0-pre1 tenían barras invertidas en los nombres).

## 2026-12-14 — OpenVoxel ModLoader 1.2.0-pre1 (client + server, pre-release, game 0.0.8-Debug)

Update the client and the server together: 1.2.0 moves items, inventory, drops, crafting and containers to the
game's own (server-side) systems, so a 1.2.0 client needs a 1.2.0 server (singleplayer included, see below).

**EN — client**

- Works on **0.0.8-Debug**: block placement and the version check fixed (the game no longer has `Protocol.VERSION`;
  the build id comes from the game).
- **Native inventory**: the ModLoader inventory, hotbar and drops are gone; the client shows the game's own and the
  server owns them, so mod items no longer desync, vanish or duplicate. Hunger and armor are drawn over the native
  hearts and hotbar.
- **Server mods in singleplayer**: the integrated server loads the ModLoader server core (`instance/server`) and the
  plugins in `instance/plugins`, so singleplayer has the same items, crafting, chests and commands as a server.
- **Inventory screen (I)**: the game's inventory screen turns the window grey in 0.0.8-Debug (also without mods);
  ModLoader opens its own screen on the native inventory (left / right / Shift click, Q and Ctrl+Q drop, number keys,
  button to crafting).
- **Crafting (C)** with the server's recipes: 2x2 anywhere, everything at a crafting table; shows what you can make
  and what is missing; click 1, right click 8, Shift all.
- Chest, crafting table and bed are placed and used through the server (`/mlplace`, `/mlinteract`): native chest
  window saved with the world, bed sets the respawn point, breaking them gives the item back.
- Loot: blocks drop again (grass → dirt, ores → material, pickaxe needed for stone and ores); pig and zombie loot is
  dropped by the server.
- Titles, action bar, sidebar and Tab completion of server commands.
- For mod developers: `-Dml.autostart=<world>`, `-Dml.autorun="/a;/b"`, `/mlinv`.

**EN — server**

- Dedicated server for game **0.0.8-Debug**: the game jar no longer has `ServerMain`, so
  ModLoader-Server ships `ServerBoot` (`java -jar ModLoader-v1.2.0-pre1-vgame-0.0.8-Debug-server.jar`
  or the start scripts). It runs the game's own `GameServer` headless with the unmodified game jar:
  world folder (same format as singleplayer saves), `--port`, `--world`, `--seed`, `--online-mode`,
  `--auth-server`, `--server-id`, `--save-interval`, stdin console, autosave, clean shutdown that saves
  the world. `plugins/ModLoader-core.jar` (descriptor only) lets plugins `depend` on `ModLoader`.
  Start scripts for Windows (`start.bat`/`start.ps1`) and Linux/macOS (`start.sh`).
- Native items: the 55 ModLoader items (tools, swords, armor, food, materials, crafting table, chest,
  bed) are registered as real game materials with textures, synced to every client by the game.
  Server-side food (eat to heal), sword melee on swing, tool/weapon durability (NBT `modloader:damage`).
- `/give [player] <item> [count]` replaces the native one with permissions and other-player targets;
  `/items [filter]`; `/save`; `/version` shows game, ModLoader and client.
- Plugin API `com.happyuky7.openvoxelmoding.server.api`: `ModLoader.command(...)` builder (permission,
  usage, aliases, player-only, per-argument Tab completion), `ModItems` (declare native items once),
  `Tasks`/`Task` (later, every, countdown), `Configs`, titles / action bar / sidebar, MOTD and max
  players, placeholders, `saveWorld`, events `ModdedClientJoinEvent` and `PlayerMeleeEvent`.
- Control channel additions (`ML:` lines): `comp` (Tab completion answers to `/mlcomplete`), `title`,
  `actionbar`, `sidebar`; `/mluse` (right-click in the air). The old `give` message is no longer sent.
- Crafting on the native inventory (`/mlcraft`, recipe list sent to ModLoader clients), chests as native containers
  saved with the world, beds, `/mlplace` for ModLoader blocks (`ModItems.Builder.placesBlock`), block loot,
  `/clear [player] [item]`, singleplayer host is op (honours the world's cheats setting).
- ModLoader-Server-Example (HungerGames 0.2.0) rewritten on the new API.

**ES — cliente**

- Funciona en **0.0.8-Debug**: arreglados colocar bloques y la comprobación de versión.
- **Inventario nativo**: desaparecen el inventario, la hotbar y los drops propios del ModLoader; el cliente muestra los
  del juego y el servidor los controla, así que los ítems de mods ya no se desincronizan, desaparecen ni se duplican.
- **Mods de servidor en un jugador**: el servidor integrado carga el núcleo del ModLoader (`instance/server`) y los
  plugins de `instance/plugins`.
- **Inventario (I)**: la pantalla de inventario del juego deja la ventana gris en 0.0.8-Debug (también sin mods); el
  ModLoader abre la suya sobre el inventario nativo (clic izquierdo / derecho / Shift, Q y Ctrl+Q, teclas numéricas).
- **Crafteo (C)** con las recetas del servidor: 2x2 en cualquier sitio y todo en la mesa de crafteo.
- Cofre, mesa de crafteo y cama se colocan y usan a través del servidor: ventana nativa del cofre guardada con el
  mundo, la cama marca el punto de reaparición y al romperlos devuelven el ítem.
- Loot: los bloques vuelven a soltar objetos y el loot de cerdos y zombis lo suelta el servidor.
- Títulos, action bar, sidebar y autocompletado de comandos del servidor.
- Para desarrollar mods: `-Dml.autostart=<mundo>`, `-Dml.autorun="/a;/b"`, `/mlinv`.

**ES — servidor**

- Servidor dedicado para el juego **0.0.8-Debug**: el jar del juego ya no tiene `ServerMain`, así que
  ModLoader-Server incluye `ServerBoot` (`java -jar ...-server.jar` o los scripts de inicio). Ejecuta el
  `GameServer` del propio juego sin ventana y sin modificar el jar: carpeta de mundo (mismo formato que
  los mundos de un jugador), `--port`, `--world`, `--seed`, `--online-mode`, consola, autoguardado y
  apagado limpio que guarda el mundo. Scripts para Windows y Linux/macOS.
- Ítems nativos: los 55 ítems del ModLoader se registran como materiales reales del juego con sus
  texturas y llegan a todos los clientes. Comer, golpe con espada y durabilidad en el servidor.
- `/give [jugador] <ítem> [cantidad]` con permisos, `/items`, `/save`.
- API para plugins: constructor de comandos con autocompletado, `ModItems`, `Tasks`, `Configs`,
  títulos / action bar / sidebar, MOTD, `ModdedClientJoinEvent` y `PlayerMeleeEvent`.
- Canal de control: mensajes nuevos `comp`, `title`, `actionbar`, `sidebar` y `/mluse`.
- Crafteo sobre el inventario nativo, cofres como contenedores nativos, camas, `/mlplace`
  (`ModItems.Builder.placesBlock`), loot de bloques y `/clear [jugador] [ítem]`.
- Ejemplo HungerGames 0.2.0 reescrito con la nueva API.

## 2026-10-18 — OpenVoxel ModLoader 1.1.0-pre3 (client + server, pre-release)

- Native blocks: `ctx.nativeBlock(id)...register()` adds real `BlockType` constants (BlockType `<clinit>` extended
  in memory, ASM-generated subclass), deterministic type ids 1024..4095 shared by client and server; the agent
  also runs on dedicated servers (`agent/`, `=server`). Registration in `onLoad` is deferred safely.
- `/give [player] <item> [count]` like Minecraft (inventory, stacking, drops overflow, never replaces the held item),
  server-routed with `openvoxel.command.give(.others)`.
- Tab list header/footer: YAML lists or `
` text (several lines).
- Full Javadoc published on the website; template mod no longer spams chat (`/where`).
- Server list MOTD (`gameplay.motd`, agent patches the status reply) and real max players; join message is `gameplay.welcome-message`.
- Tab completion per argument position.
- Client and server code split into packages; `Permissions` moved to `server.permissions` (breaking for plugins).

## 2026-10-18 — OpenVoxel ModLoader 1.1.0-pre2 (client + server, pre-release)

- Client: ModLoader block code stored in the block state (bits 32..55 hash of namespace:path, facing 56..57)
  so blocks mesh with world lighting, persist in saves and sync to other ModLoader players; BlockRegistry +
  `ModContext.registerBlock`; death screen; Minecraft pick block; explained connection errors; game-styled main menu.
- Server: `Permissions` API (provider interface), ops.yml / permissions.yml, every command gated by a node,
  `/op /deop /gamemode /whitelist /msg /spawn /setspawn /warp /setwarp /delwarp /warps /perms`, tablist.yml,
  `gameplay` section in server.properties.yml; start scripts remove older core jars from plugins/.

## 2026-10-18 — OpenVoxel ModLoader 1.1.0-pre1 (client, pre-release)

- Torches: wall torches (tilted model variant via `BlockType.getModel(state)` hook, facing +
  "upside" bit in the state), support rules (pop off when the block below/behind breaks),
  never replaced by placed blocks (`BlockPlacement.canReplaceInto` hook).
- Client-side mobs (`Mobs`): pig and zombie box models, wander/chase AI, melee combat with
  swords/knockback, drops (porkchop, rotten flesh), `/mobs` command.
- Recipe book (`RecipeBook`) in the survival inventory (2x2) and crafting table (3x3).
- Creative inventory rewritten: icon tabs (blocks, tools, combat, food, materials,
  inventory), counts shown, Minecraft right-click semantics; `/clear`.
- Chat: suggestion popup with argument completers, Up/Down selection; Tab player list (`Net`).
- Control channel for ModLoader servers (`ML:` chat lines: hello, cmds, gm, tab);
  `/mlhello` on join; game mode requests go to the server when it answers.
- Fix: camera aspect synced to the framebuffer every frame — menus on maximized/fullscreen
  windows were drawn stretched and clicks missed the buttons.
- First-person arm pose, chest tile textures, `ModContext.setHotbarSlot`.

## 2026-10-12 — OpenVoxel ModLoader 1.0.0 (repo split)

- Project split into `repos/` for the GitHub org OpenVoxel-ModLoader: `modloader-client`
  (agent, examples, instance, scripts), `modloader-server` (core plugin + HungerGames
  example + start scripts), `docs` (static Pages site), `voxelnames` (API + site).
- Brand "Voxelite" → "OpenVoxel ModLoader"; jars `ModLoader-v1.0.0-vgame-0.0.8-client.jar`
  and `ModLoader-v1.0.0-vgame-0.0.8-server.jar` in each repo's `dist/`.
- Scripts for Windows and Linux: `launch.bat/.ps1/.sh` (client; tells the user to pick
  0.0.8-Debug in EN/ES), `start.bat/.ps1/.sh` (server, interactive console), `build.bat/.sh`
  + Gradle wrapper 9.1 with `OPENVOXEL_GAME_JAR` / `OPENVOXEL_SERVER_JAR`.
- GitHub Actions: build + release-on-tag for client/server, Pages deploy for docs.
- Docs site made static (markdown bundled, hash router, `public/mods.json` catalogue).

## 2026-10-12 — Voxelite Loader 0.8.0 (fifth pass)

- Loader moved to the standard layout `src/main/java/com/happyuky7/openvoxelmoding/loader`
  (package = folder) and `src/main/resources`; Gradle build (`build.gradle.kts`, wrapper
  9.1) producing the same fat agent jar as `build.bat`. Old jars archived.
- Crafting (`Recipes`, `Containers`): 2x2 grid in the survival inventory, 3x3 crafting
  table; shaped recipes at any offset/mirrored (sticks, torches, slabs, stairs, doors,
  glass, tools/swords/armor per tier, golden apple, bread, crafting table, chest, bed).
- Materials: ores drop coal/ingots/gems; stick, redstone, lapis; leaves may drop apples.
- Tiles (`Tiles`): crafting table, chest (27 slots, persisted per world seed) and bed
  (sleep at night → morning + spawn point) placed on real engine blocks and drawn over
  them; right click opens them, breaking drops the tile (and chest contents).
- `GameEventManager.fire` hook routes right clicks on tiles; `applyEdit` registers tiles.

## 2026-10-12 — Voxelite Loader 0.8.0 (fourth pass)

- Rebindable controls (`Keybinds`): Minecraft defaults (Shift sneak, Ctrl sprint, Q drop);
  the engine's own `GLFW.glfwGetKey` calls in InputHandler are redirected through
  `Hooks.glfwGetKey` so remaps apply everywhere. Controls screen: click a key, press the
  new one, Reset. Saved as `keys.*` in user-config.properties.
- Drop items: Q throws one (Ctrl+Q the stack) along the view direction with a pickup
  delay; in the inventory Q drops the hovered/carried stack, clicking outside the window
  or closing it with something carried throws it too.
- Skins: the launcher-cached skin is applied immediately on world enter (server skin/model
  replaces it when it arrives); with a custom server model the skin texture is still used
  for previews and the first-person arm.
- Web: skin proxy cache 60 s with `?refresh`, profile page bypasses caches.

## 2026-10-12 — Voxelite Loader 0.8.0 (third pass)

- Drops are world entities (`Drops`): broken blocks pop out, fall, spin, magnet to the
  player and stack into the inventory; pickup popup + sound.
- Eating: hold right click 1.6 s with crunch sounds and a first-person animation; food is
  consumed from the stack.
- Sounds (`SoundSystem`): named events (step/break/place/pickup/eat/pop/hurt/click) play
  WAVs from `client/instance/sounds/` (numbered variants) with synthesized fallbacks.
- Music (`Music`): shuffled `client/instance/music/*.wav`, Options → Music, `/music`.
- Lighting (`Lighting`): chunk shader replaced after the engine compiles its own — distance
  fog blended with the sky colour, softer light curve, stronger AO, cool night / warm
  torch tint; Options → Fog.
- Flight: horizontal boost to ~11 m/s × fly speed, vertical speed softened.
- Skins: the local uuid is always treated as local even when the server lists it as a
  remote player; no server skin → launcher cache / default is applied.
- Menus: closing a loader screen no longer unpauses mouse look while another menu (pause,
  inventory) is still open.
- Server: `HungerGames` plugin (`projects/hungergames`, `/hg start|stop|status`).
- Web workspace switched to pnpm (`pnpm-workspace.yaml`, `allowBuilds: esbuild`).

## 2026-10-12 — Voxelite Loader 0.8.0 (second pass)

- Loader renamed **Voxelite Loader**; JAR `OpenVoxelModLoader/Voxelite-0.8.0.jar`.
- Items: swords, pickaxes/shovels/axes, armor (4 tiers) and food with generated sprites;
  hotbar/inventory now hold `Items.Stack` (block or item, with count).
- Survival: hunger + regeneration + starvation, eating (right click), armor slots and armor
  bar, hearts/hunger/armor HUD above the hotbar, fall damage reduced by armor.
- Mining: hold left click; break time per block and tool (pickaxe/shovel/axe, tier speed),
  blocks that need a tool drop nothing without it; drops stack into the inventory; placing
  consumes blocks (`VoxelEngine.applyEdit` hook).
- Creative inventory: tabs Blocks / Tools / Combat / Food, pagination (wheel), armor slots,
  shift-click quick move, tooltips with stats.
- Third person (F5) shows the held block/item in the right hand; cape and elytra wings
  rendered locally (`config/cape.png`, vanilla cape layout, default generated).
- Sneak (Ctrl) edge guard for bridging (`PhysicsEngine.moveHorizontal` hook).
- Chat: formatting codes shown literally in the input field, colored only when printed;
  Tab completion (commands + players), Up/Down sent history, wheel/PageUp/PageDown scroll
  with scrollable history view; `/help` lists client commands then forwards to the server.
- Languages: `Lang` with bundled en_us/es_es, mod `assets/<id>/lang/*.json`, instance
  `lang/*.json`; Options → Language; all loader UI strings translated.
- Resource packs: `client/instance/resourcepacks/<name>/...` overrides textures
  (`Texture.decode` hook), Options → Textures switches live.
- Skins: previews and the first-person arm use the applied skin; offline fallback to the
  launcher's cached skin in `Game/skins`.
- ESC always closes only the current loader screen.
- Mod API: `onFrame`, `ModContext.chat/registerCommand/translate/getInstanceDirectory`;
  example mods in `examples/` (hello-mod, hud-clock, block-counter).
- Server: HappyModdingTest 1.2.0 adds an interactive console (stdin), `/help` with colors,
  `/say`, `/list`, `/kick`, `/stop`; `launch-server.ps1` now shows output live and logs it.
- Web: `web/` monorepo — Fastify API (profiles, skin/model proxy, mods catalogue with
  uploads/downloads, markdown docs per language) + VoxelNames (React/Vite, 2D skin
  renderer, account linking) + Voxelite Hub (mods, tutorials, docs, upload), i18n en/es.

## 2026-10-12 — v8 (Minecraft-style client)

- Loader wraps game methods in memory with ASM (`Transformer` + `Hooks`); the JAR on disk
  is untouched.
- Minecraft-style menus/options/mods/controls/skin/account screens.
- Creative / Survival modes, first-person hand, F3 debug screen, Steve/Alex two-layer skins
  with upload, chat colors and client commands, session fix, MC-style hotbar/inventory.

## 2026-10-12

- Added Java-agent mod loading and isolated ModsSystem layout, client menus, inventory,
  F3 overlay, sound, server wrapper and HappyModdingTest plugin.
