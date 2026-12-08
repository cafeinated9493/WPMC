# waterpark-mc-bridge

FOR ANY QUESTIONS OR ISSUES PLEASE REACH OUT TO ME: x.com/@Caffeinated9493

SOURCE CODE IS COMING SOON!

Crossover mod that puts your **Minecraft (Java, Fabric) player inside
Waterpark Simulator**: Minecraft runs the player (movement physics, inventory, held item), while
Waterpark Simulator runs and draws the park. A small **Rust bridge** sits between the two mods.

It is modelled on **SkyCraft** (Skyrim + Minecraft, https://github.com/chasmlol/SkyCraft, MIT).
[`docs/SKYCRAFT_NOTES.md`](docs/SKYCRAFT_NOTES.md) explains how SkyCraft is built.

> **Status:** playable and tested in both games on Windows: the bridge, the Minecraft Fabric mod and the
> Waterpark BepInEx plugin all connect and run together. See [INSTALL.md](INSTALL.md) to install it and
> [Test results](#test-results) for the automated tests.
> This is a fan project, not affiliated with Mojang/Microsoft or CayPlay. You need to own both games.

## Install and play

New to modding? Follow the beginner guide **[INSTALL.md](INSTALL.md)**. In short (Windows):

1. Install **BepInEx 6 bleeding edge, IL2CPP, Windows x64** (6.0.0-be.793) into the Waterpark Simulator folder and
   start the game once through Steam.
2. In **Prism Launcher**, create an instance with **Minecraft 26.3 + Fabric Loader 0.19.5** and add
   **Fabric API 0.162.0+26.3**.
3. Put `wpmc-0.0.1.jar` in the instance's `minecraft\mods`, `WaterparkBridge.dll` in Waterpark's `BepInEx\plugins`,
   and `wpmc-bridge.exe` anywhere.
4. Start in this order: bridge, Minecraft, then Waterpark **through Steam**.

Ready-built files are published on the GitHub **Releases** page when available; otherwise build them below.

## Architecture

```mermaid
flowchart LR
    subgraph MC["Minecraft 26.3 (javaw, window hidden later)"]
        FM["Fabric mod (minecraft-mod/)<br/>WpmcClient: PlayerState every tick<br/>InputReplay / CollisionStore"]
    end
    subgraph BR["wpmc-bridge (Rust, bridge/)"]
        R["Router: handshake, roles,<br/>direction rules, seq check,<br/>latest-value + collision cache,<br/>heartbeats, logging"]
    end
    subgraph WP["Waterpark Simulator (Unity IL2CPP)"]
        BP["BepInEx 6 plugin (waterpark-mod/)<br/>AvatarPuppet, CollisionExporter,<br/>input forwarding, Harmony hooks (TODO)"]
    end
    FM -- "PlayerState, TeleportAck, InteractRequest" --> R
    R -- "Teleport, InputEvent, InteractResult, Collision*" --> FM
    BP -- "Teleport, InputEvent, InteractResult, Collision*" --> R
    R -- "PlayerState, TeleportAck, InteractRequest" --> BP
```

Everything runs on one PC. Both mods are TCP clients of the bridge on `127.0.0.1:47560`.

### Who owns what (same split as SkyCraft)
| Concern | Owner | How |
|---|---|---|
| Player position, velocity, gravity, jumping, step-up | **Minecraft** | MC physics, collision fed from Waterpark geometry (milestone 4) |
| Inventory, held item, health | **Minecraft** | reported in `PlayerState` |
| World, guests, staff, attractions, saves | **Waterpark** | unchanged game logic |
| Rendering of the world | **Waterpark** | MC window hidden; MC avatar drawn in Waterpark |
| OS input focus, mouse look | **Waterpark** | forwards keys/buttons and absolute look as `InputEvent` |
| Interactions with park systems | **Waterpark** | MC sends a ray (`InteractRequest`), WP resolves it |

### SkyCraft concept → this project
| SkyCraft | Here |
|---|---|
| SKSE plugin (C++) in Skyrim | BepInEx 6 IL2CPP plugin (C#) in Waterpark (`waterpark-mod/`) |
| Fabric mod | Fabric mod (`minecraft-mod/`) |
| Shared memory `Local\SkyCraft_v1`, 2 processes | localhost TCP via a 3rd process, the Rust bridge (`bridge/`) |
| `protocol/skycraft_protocol.h` + `Proto.java` | `protocol/wpmc_protocol.h`, mirrored in Rust, Python, Java, C# |
| `SkyState` / `McState` seqlock slots | `Teleport` / `PlayerState` messages, latest value cached by the bridge |
| Input ring (16-byte `InputEvent`) | `INPUT_EVENT` (same 16-byte layout) |
| Collision ring: `kColClear` epoch, `kColTris`, `kColRegion` | `COLLISION_CLEAR` epoch, `COLLISION_CHUNK` triangles per 16³ cube |
| `teleportSeq` / `teleportAck` | `Teleport.teleport_seq` / `TELEPORT_ACK` |
| Skyrim player kept as a puppet | Game player should become a puppet (milestone 2; capsule placeholder now) |
| Event ring (`kEvHitActor`, ...) | `INTERACT_REQUEST` / `INTERACT_RESULT` |
| Heartbeats in the header, 3 s / 8 s timeouts | `HEARTBEAT` frames, 5 s bridge timeout, socket close = instant |
| `tools/fake_skyrim.py`, `fake_guest.py` | `tools/fake_waterpark.py`, `tools/fake_minecraft.py`, `tools/run_e2e.py` |
| Overlay pixels + render ring (MC draws blocks/HUD for Skyrim) | not needed yet: Waterpark draws everything; only the avatar is MC-specific |

## Why localhost TCP (not shared memory like SkyCraft)
- **There are three processes, not two.** You asked for a Rust bridge in the middle. With a broker,
  TCP gives each mod a single client socket. Shared memory would need two mappings (or a three-party
  layout) with seqlocks and rings written in Rust, Java and C#.
- **Both runtimes have sockets built in.** Java's standard library has them, and so does the .NET 6
  class library that BepInEx 6 plugins run on (the plugin code is ordinary managed .NET, not
  IL2CPP-compiled). Shared memory needs Win32 calls through FFM in Java (SkyCraft does this) and
  P/Invoke in C#.
- **The bandwidth is tiny.** `PlayerState` is 132 bytes on the wire at 20 Hz, about 2.6 KB/s.
  Collision is sent only when it changes. SkyCraft needs shared memory mostly because it ships
  overlay frames up to 3840×2160×4 bytes and meshes every frame. Here the game already renders the world.
- **Latency is negligible.** Loopback TCP with `TCP_NODELAY` adds well under a millisecond (typical
  figure, not measured here), which is nothing next to Minecraft's 50 ms tick.
- **Easier to test and debug.** The bridge and fakes run on Linux/macOS/Windows. SkyCraft's fakes
  need Windows (`ctypes.windll`, mmap `tagname`). A closed socket is an instant disconnect signal.
- **Safety.** The bridge binds `127.0.0.1` and refuses non-loopback peers.
- **Upgrade path.** If a later milestone streams heavy data (avatar meshes or skins every frame), add
  a shared-memory side channel for that payload only. Keep control messages on TCP.

## Bridge behaviour
Specified in [`protocol/PROTOCOL.md`](protocol/PROTOCOL.md) and implemented in `bridge/src/router.rs`:
- **Handshake:** the first frame must be `HELLO`, with one connection per role.
- **Version:** checked on every frame.
- **Direction rules:** each message type has one allowed sender.
- **Ordering:** `seq` must increase per connection.
- **Caching:** the bridge keeps the latest `PlayerState`, the latest `Teleport`, and the collision
  cache for the current epoch. A late-joining side is replayed what it missed, so start order
  doesn't matter (the end-to-end test starts Minecraft 1.5 s late on purpose).
- **Liveness:** heartbeats in both directions and a 5 s timeout.
- **Disconnects:** if Waterpark drops, Minecraft gets `RELEASE_ALL` so no key stays held.
- **Logging:** stderr via `WPMC_LOG=error|warn|info|debug`, with periodic stats lines.

## Layout
```
protocol/        wpmc_protocol.h (byte layout, source of truth), PROTOCOL.md (behaviour)
bridge/          Rust crate wpmc-bridge (std only): protocol.rs, router.rs (pure logic), server.rs (TCP),
                 coords.rs (Unity<->MC maths), main.rs (CLI); tests/tcp_end_to_end.rs
tools/           test harness without the games: wpmc.py (Python protocol), fake_waterpark.py (--stress),
                 fake_minecraft.py, run_e2e.py, test_geometry.py; coop-gametest.sh (two-client co-op game test)
minecraft-mod/   Fabric client mod (Java 25, MC 26.3, Mojang names) - builds; client game test + stress test (-PwpmcStress=true)
waterpark-mod/   BepInEx 6 IL2CPP plugin (C#, net6.0); src/Geo = pure C# geometry (worker thread),
                 tests/GeoTests = off-Unity checks + benchmark (dotnet run -c Release)
docs/            SKYCRAFT_NOTES.md, GAME_CLASS_MAP.md
```

## Build and run
**Bridge** (Rust 1.75+):
```sh
cd bridge
cargo test                    # 19 unit + 2 TCP integration tests
cargo build --release
./target/release/wpmc-bridge  # --listen 127.0.0.1:47560 --heartbeat-timeout-ms 5000 --stats-interval-s 10
```
**End-to-end test without either game** (Python 3.8+, stdlib only):
```sh
python3 tools/run_e2e.py      # starts the bridge + both fakes, writes tools/e2e-result.log (not in the repo)
```
Or run the pieces by hand in three terminals: the bridge, then `python3 tools/fake_waterpark.py`,
then `python3 tools/fake_minecraft.py`. Then swap one fake for the real mod as it comes alive. That's
the same workflow SkyCraft uses `fake_skyrim.py` for.

**Minecraft mod** (Java 25 required; e.g. Eclipse Temurin 25 from https://adoptium.net):

| Component | Version (checked 2026-10-09 on meta.fabricmc.net / maven.fabricmc.net) |
|---|---|
| Minecraft | 26.3 (latest stable; unobfuscated, so no mappings line) |
| Fabric Loader | 0.19.5 |
| Fabric API | 0.162.0+26.3 |
| Fabric Loom | 1.18.3 (plugin id `net.fabricmc.fabric-loom`) |
| Gradle (wrapper) | 9.7.1 |
| JDK | Temurin 25.0.4.1 |

```sh
cd minecraft-mod
./gradlew build               # -> build/libs/wpmc-0.0.1.jar (copy into .minecraft/mods with Fabric API)
./gradlew runClient           # dev client (needs a desktop), connects to the bridge on port 47560
```
To bump versions, check https://fabricmc.net/develop and edit `gradle.properties`.

**Headless client game test** (`src/gametest/`). This starts the real Minecraft client, the release
bridge (`bridge/target/release/wpmc-bridge`, port 47570) and a Java fake Waterpark. It creates a world,
then checks the PlayerState stream, the teleport ack and position, that holding W moves you more than
3 blocks in a straight line, and the right-click InteractRequest/Result round trip. At the end it saves a screenshot to
`build/run/clientGameTest/screenshots/`. On a machine with no display:
```sh
(cd bridge && cargo build --release)
sudo apt-get install xvfb mesa-vulkan-drivers   # software Vulkan (lavapipe)
cd minecraft-mod
XDG_RUNTIME_DIR=$(mktemp -d) xvfb-run -a -s "-screen 0 1280x720x24" ./gradlew runClientGameTest
```
Under Xvfb, Minecraft 26.3's OpenGL backend fails ("Couldn't find matching GLX visual"), so it falls back
to Vulkan, which works with Mesa lavapipe. On a normal desktop just run `./gradlew runClientGameTest`.

**Waterpark plugin** (.NET SDK 6 or newer):
1. Install BepInEx 6 IL2CPP bleeding edge (6.0.0-be.793 is the tested build; BepInEx 5 can't load IL2CPP games).
2. Run the game once so `BepInEx\interop` is generated.
3. Build it, pointing `GameDir` at **your** Waterpark Simulator folder:
   ```sh
   cd waterpark-mod
   dotnet build -c Release -p:GameDir="<your Waterpark Simulator folder>" -p:GameHooks=true
   # -> bin/Release/net6.0/WaterparkBridge.dll
   ```
   `GameDir` is the folder that contains `WaterparkSimulator.exe`, e.g.
   `C:\Program Files (x86)\Steam\steamapps\common\WaterPark Simulator` (the default in the csproj, used only if you
   don't pass `-p:GameDir`) or `D:\SteamLibrary\steamapps\common\WaterPark Simulator`. You can also set a `GameDir`
   environment variable. Always use `-p:GameHooks=true`: that build contains the real game hooks.

## IL2CPP and obfuscation caveats
- Waterpark Simulator is **Unity IL2CPP** (it switched from Mono in a January 2026 update) and its
  code is **obfuscated**. Community mods confirm it needs BepInEx 6 IL2CPP, and modders have to
  re-map names after updates.
- The game class and member names the plugin uses are listed in [`docs/GAME_CLASS_MAP.md`](docs/GAME_CLASS_MAP.md)
  (read from a BepInEx-generated interop; no game files are in this repo). If a game update renames something,
  find the new names in **your own install**:
  - open the BepInEx-generated `BepInEx\interop\Assembly-CSharp.dll` in **ILSpy / dnSpyEx**, or
  - dump with **Cpp2IL** or **Il2CppDumper** (`GameAssembly.dll` + `global-metadata.dat`), and
  - confirm in-game with **Unity Explorer** (IL2CPP build).
- Unity message names (`Update`, `LateUpdate`, ...) usually survive obfuscation and are good anchors.
- Expect every game update to break hooks. Keep all of them in `GamePatches.cs` so re-mapping
  touches one file.
- In IL2CPP interop, use `TryCast<T>()` (not `is`/`as`) on game objects. Injected MonoBehaviours
  need the `(IntPtr)` constructor. Keep Unity calls on the main thread (`BridgeClient` stays pure .NET).
- CayPlay's stated stance is "your game, your decision": they don't support mods but don't punish
  them. No anti-cheat is known. Waterpark Simulator also has online co-op, which this project ignores
  (local player only). Don't use the mod in other people's sessions.

## Roadmap (honest)
| # | Milestone | Status | Done when |
|---|---|---|---|
| 1 | Bridge + fake clients exchange player state | **Done, tested** | fakes pass: teleport/ack, PlayerState stream, input replay, collision replay to a late joiner, interaction round trip |
| 2 | MC avatar appears in Waterpark Sim | MC `PlayerState` sender tested in the client game test; `AvatarPuppet` capsule untested | a capsule follows your MC player in the park; coordinate mapping verified; then the game's own player becomes the puppet (hook needed) |
| 3 | Input routing | MC side compiles: WASD/jump/sneak/sprint, hotbar 1-9, E/Q and mouse buttons go through `KeyMapping.setDown`/`click`. The game test only covers W and right-click. The Waterpark side is a skeleton | Waterpark window keeps focus; WASD/jump/sneak/sprint/mouse reach MC; game's own movement suppressed; MC window hidden but "focused" (SkyCraft's `WindowMixin`/`InputBridge` are the reference); clicks/hotbar through MC's handlers; check whether the game uses the new Input System |
| 4 | Collision export Waterpark → MC | **MC side done, tested** (client game test + fakes + stress test); Waterpark exporter tested in-game once (worked, but stuttered); 4b makes it time-sliced and cached, retest pending | MC player walks on decks, up stairs/ramps, blocked by walls, in survival with no rubber-banding. Done: `CollisionExporter.cs` (OverlapSphere → Box/Sphere/Capsule/Mesh/Terrain colliders + `Slide.combinedCollider`), MC `EntityCollisionMixin` (1/8-block voxel shapes merged into vanilla collision on client and integrated server) + `ServerFloatingMixin`; slide/ragdoll follow mode |
| 6 | Minecraft HUD/hand/body in Waterpark | **MC side done, tested** (client game test: overlay frames, inventory click-move, UI mode, hotbar keys, chat text, skin, block placement on park collision); **Waterpark side compiles, untested in-game** | MC HUD + hand drawn over Waterpark via shared memory; Right Alt UI mode; MC player model with the real skin in third person; keys 1-9 always MC hotbar |
| 7 | Minecraft blocks/entities drawn in Waterpark | **MC side done, tested** (client game test: blocks, models, atlas, incremental updates, pig/items spawn/states/despawn); bridge cache + replay tested; mesher tested off-Unity with a preview render; **Waterpark rendering compiles, untested in-game** | placed blocks appear textured in the park; nearby players/items/mobs move smoothly |
| 7b | Real entity/block-entity models, park collision for mobs/items/arrows, hittable guests, jump height, particles, sneak/sprint | **MC side + bridge tested** (entity client game test: models, chests/shulkers with lid animation, collision, arrows sticking, GUEST_HIT, jump apex 1.75 m, particles, Left Ctrl sprints, Left Shift crouches and stops at a park ledge); model preview rendered off-Unity; **Waterpark side compiles, untested in-game** | mobs look like Minecraft; arrows knock guests over |
| 7c | See-through blocks (plants, panes, doors, glass, water) and TNT | **MC side + bridge tested** (world game test: transparency scene with ~30 non-full blocks, real shapes, cutout alpha kept, no solid-layer leaks; entity game test: primed TNT lands on the park floor, flashes and swells, explodes, the fake guest gets an explosion GUEST_HIT, the player is pushed and stops at the park wall, park collision unchanged); mesher + preview tested off-Unity; **Waterpark side compiles, untested in-game** (shader probe, geometry fallback, sorting, TNT visuals) | plants show without black squares; TNT blows guests over |
| 7d | Slides with the Minecraft body, Minecraft water vs park collision, guests around blocks, missing-ground fix | **MC side + bridge tested** (entity game test: 40 PLAYER_FOLLOWs along a slide tube, client within 0.07 blocks, no fall damage; park water: spreads on the park floor, blocked by the park wall, pours off the edge, none under the floor; world game test: obstacle flags); ragdoll pose solver + obstacle merge + cube-cap priority tested off-Unity (GeoTests); **Waterpark side compiles, untested in-game** | the body lies on the slide; guests walk around a fence; no hole in the ground |
| 8 | Waterpark sun lights Minecraft's hand; day/night sync | **Hand lighting done** (overlay game test: arm bright with the sun on its side, dark with the sun opposite); WP sender compiles, untested in-game. Day/night sync queued | hand lit from the correct side; MC time follows the park clock |
| 5 | Interactions with park systems | Request/result plumbing only | MC "use" triggers the game's interact path (pick up trash, open shop, ride slide); water physics; guests react to the MC player |

Beyond that: auto-launching MC from the plugin (SkyCraft's `Launcher.cpp` + Prism approach), save/load
coupling, and co-op.

## Test results
Run on Linux x86_64, rustc/cargo 1.85.1, Python 3) on 2026-10-09. 
- `cargo test`: **28 passed, 0 failed** (2026-10-10; 26 unit tests covering protocol layout, routing rules, replay
  cache, timeouts and coordinate maths, plus 2 real-TCP integration tests).
- `python3 tools/run_e2e.py`: **E2E PASS**, with exit codes bridge 0, fake_waterpark 0, fake_minecraft 0.
  Minecraft joined 1.5 s late and received 6 replayed frames: clear + 4 collision chunks + teleport.
  It landed on the exported deck at y=0, walked +X for 3 s and was stopped by the exported wall at
  x=7.623 (wall at 8, radius 0.3). The interaction round trip returned `placeholder:slide_entrance`.
  The Waterpark fake received at least 40 PlayerStates (the PASS threshold).
- **Protocol interop of the skeleton mods**. These use only the files
  that don't need the games:
  - `waterpark-mod` `Protocol.cs` + `BridgeClient.cs` compiled with the .NET 8 SDK and run as the
    Waterpark side. Result: welcome received, teleport delivered and acked, 60 PlayerStates decoded.
  - `minecraft-mod` `Proto.java` + `BridgeConnection.java` + `CollisionStore.java` compiled with
    JDK 21 and run as the Minecraft side (before the Gradle build existed). Result: 6 frames replayed, all 12 collision triangles
    parsed, teleport acked, input events decoded.
- **Minecraft mod build** (JDK Temurin 25.0.4.1, Gradle 9.7.1): `./gradlew build` reports
  **BUILD SUCCESSFUL** with no compile errors and produces `minecraft-mod/build/libs/wpmc-0.0.1.jar`.
- **Fabric client game test**, run headless under Xvfb with the
  Vulkan backend on Mesa llvmpipe: **PASS**, with 75 PlayerStates. The teleport was acked and applied at
  (0.5, -60, 0.5) with yaw -90. Holding W for 40 ticks moved the player dx = 8.63 with no z drift, and the
  bridge reported the same position. 1 InteractRequest was answered. `BUILD SUCCESSFUL`.
- **Milestone 4 (collision), 2026-10-09:**
  - Client game test: **PASS**. 624 test triangles in 4 cubes, survival mode, geometry at y=200:
    - landed on the floor at y=200.0, then walked into the wall and stopped at x=7.575 (wall at 8)
    - stairs: climbed to y=202.0
    - ramp: climbed to y=201.5
    - tube: rested at 201.5 (bottom 201.425), then walked downhill to y=201.25
    - client and server positions agreed within 0.05 at every check; no kick
  - `run_e2e.py`: **E2E PASS** with the same layout (floor, wall, stairs, ramp and tube lanes).
  - `cargo test`: 21 passed. The bridge itself is unchanged.
  - Waterpark mod: both variants build against the game's interop assemblies with 0 errors and 0 C# warnings.
- **Milestone 4b (collision stutter), 2026-10-09:**
  - Diagnosis from the user's test-2 `LogOutput.log`: 50 scans of 11-1243 ms (median 948 ms), each in a single frame on
    Unity's main thread. They covered 870-1190 colliders and up to 250k triangles, and repeated every 6 m or 5 s. The cause:
    under Il2CppInterop every `UnityEngine.Vector3`/`Matrix4x4` operation is a native `il2cpp_runtime_invoke` with a boxed
    result (about 22 per triangle). On top of that nothing was cached, and up to 6 x 1 MB chunks per frame were written
    synchronously.
  - Waterpark fix: time-sliced scans (`FrameBudgetMs`), pure C# geometry on a worker thread (`src/Geo`), a per-collider
    cache keyed by instance id + transform signature, one bulk copy per mesh (`Il2CppStructArray.AsSpan`), 1/16 m
    snapping + de-duplication, changed-cube-only sending (nearest first, `SendBudgetKB`), and a background socket writer.
  - Minecraft fix: `CollisionStore` builds per-block voxel shapes on a "wpmc-collision" thread and publishes immutable
    snapshots. Render/server ticks do hash lookups only, and teleports wait until pending collision is built.
  - `tests/GeoTests` (pure C#, off-Unity): **ALL PASS**. Benchmark: 239k triangles in, 190k out, built in ~214 ms on the
    worker; assemble + hash + serialise ~13 ms.
  - Stress client game test (`./gradlew runClientGameTest -PwpmcStress=true`, 172k triangles re-sent 6 times while
    walking). Client tick max **70.2 / 24.5 ms before -> 9.7 / 6.2 / 7.0 ms after**,
    p99 39.2 / 16.3 -> 6.1 / 4.0 / 4.7 ms. Server tick ~5-7 ms max in both versions.
  - Normal client game test **PASS** (wall 7.575, stairs 202.0, ramp 201.5, tube 201.5 -> 201.25). `run_e2e.py` **E2E PASS**.
    `cargo test` 21 passed (bridge unchanged). Both Waterpark variants build with 0 C# warnings.
- **Not run:** the Waterpark plugin in the real game (the user tests that), and teleports on a remote (non-singleplayer) server.- **Milestone 6 (HUD overlay, UI mode, Minecraft hand/body, block placement), 2026-10-09:**
  - Design: Minecraft renders only its GUI + hand (world rendering skipped) at Waterpark's screen size into its normal
    framebuffer, copies it to 3 GPU staging buffers, and a "wpmc-overlay" worker compares rows, un-premultiplies and writes
    changed rows into shared memory `Local\wpmc_frames_v1_<W>x<H>` (3 slots, seq + dirty rows, see `protocol/OVERLAY.md`).
    Waterpark uploads new frames with `LoadRawTextureData`/`CopyTexture` into a RawImage on a top-most Canvas. Control goes
    over the bridge (protocol v2: `UI_MODE`, `OVERLAY_CONFIG`, `OVERLAY_STATUS`, `SKIN`, input `CURSOR`/`TEXT`).
  - Client game test **PASS** incl. the new overlay test (1280x720 frames, bottom-up rows, hotbar opaque / sky transparent,
    inventory opened via UI mode and diamonds click-moved slot 36 -> 13 on client and server, keys 1-9 in both modes, chat text
    "hi wp", 64x64 slim skin received) and placement test (crosshair hits the exported floor, stone placed at (1,200,0),
    survives a collision re-send, blocks the player at x=0.700).
  - Overlay cost at 1280x720 / 30 fps (llvmpipe, software GPU): render thread **0.54 ms/frame**, worker 1.39 ms/frame,
    590 KB changed per published frame (20 of 30 frames changed).
  - `tests/GeoTests`: **ALL PASS** (+11 trigger/water tests, +20 milestone-6 tests: key map, skin UVs, winding, animation,
    shm reader, model preview). `cargo test` 23 passed. `run_e2e.py` **E2E PASS** with v2 messages (overlay config replayed to
    a late Minecraft, overlay status, skin, UI mode/cursor order). Both Waterpark variants build with 0 errors, 0 C# warnings.
- **22:00 main-ground fix, 2026-10-09:** GeoTests 134 PASS incl. a repro of the user's log (IsHole 'hole' everywhere -> no terrain
  surface and one cut rectangle per tile) and the fix (IsHole checked against TerrainCollider raycasts; holes found by
  coarse-then-edge raycasts, cell-exact, ~20% of cells probed for a pool tile, ~3% for a solid tile). Not run in the real game yet.
- **Milestone 7 (Minecraft world in Waterpark), 2026-10-09:** client game test `[wpmc-world] PASS` (stone 6 culled quads,
  slab top 0.5, stairs 11 quads, glass cutout/translucent, water translucent and biome-tinted, gold block arrives as an update,
  pig ~20 states/s and despawn, diamond + planks items); `cargo test` 24 + 2 incl. world cache/replay order; e2e PASS;
  GeoTests 124 PASS incl. mesher culling/UV/winding/slab/glass/water and a software render of the streamed test scene (`m7-preview.png`).
  Not run: the Unity rendering in the real game.
- **Milestone 6b (Minecraft mode, invisible-wall fix, water patterns), 2026-10-09:** only the Waterpark DLL changed.
  - Right Alt = Minecraft mode (wheel -> Minecraft hotbar, E -> Minecraft inventory, Waterpark's `InventoryUI.InventoryRoot`
    hidden via CanvasGroup). Non-readable MeshColliders are now ray-voxelised from above, below and the sides (the old
    height-grid walls reached down to the bounds bottom and closed every opening under canopies/arches); only colliders the
    player's CharacterController collides with are exported; floating props (WaterChecker) not exported; exact-name water patterns.
  - `tests/GeoTests` **ALL PASS** (67 checks, +18 new: column intervals, umbrella old-vs-new, wall runs, player-collision
    rules, beach-prop names). Client game test **PASS** incl. new wheel and E-inventory checks; stress max client tick 4.0 ms.
    `cargo test` 23 passed, `run_e2e.py` **E2E PASS**. Both Waterpark variants: 0 errors, 0 C# warnings.
