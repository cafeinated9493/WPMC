# Install guide (for complete beginners)

This mod lets you walk around **Waterpark Simulator** as your **Minecraft** player. You see the park through the
Waterpark window, with Minecraft's hotbar, hand and screens drawn on top of it. Minecraft blocks you place appear in the park.

It is made of three small pieces that all run on the same Windows PC:

| Piece | File | Where it goes |
|---|---|---|
| Bridge (passes messages between the two games) | `wpmc-bridge.exe` | any folder, e.g. your Desktop |
| Minecraft mod | `wpmc-0.0.1.jar` | your Prism instance's `minecraft\mods` folder |
| Waterpark mod | `WaterparkBridge.dll` | the Waterpark game folder, in `BepInEx\plugins\` |

You only do steps 2–4 once. After that you just start the three pieces (step 5) every time you play.

---

## 1. What you need

- **Windows PC** (the mod is only tested on Windows).
- **Waterpark Simulator** on **Steam**.
- **Minecraft: Java Edition** (not the Bedrock/Windows Store version).
- **Prism Launcher** – a free launcher that makes separate Minecraft installs ("instances"), so this mod doesn't
  touch your other Minecraft mods. Download: https://prismlauncher.org/download/
- **BepInEx 6** – the mod loader for Waterpark. You need the **bleeding-edge IL2CPP Windows 64-bit** build,
  **6.0.0-be.793** (the one this mod was tested with). Download:
  https://builds.bepinex.dev/projects/bepinex_be → file
  `BepInEx-Unity.IL2CPP-win-x64-6.0.0-be.793+dbc82f0.zip`.
  (BepInEx 5 or a "Mono" build will not work: Waterpark is a Unity 6 IL2CPP game.)
- **Fabric Loader 0.19.5** and **Fabric API 0.162.0+26.3** – the mod loader for Minecraft 26.3. Prism installs
  these for you (step 3). Fabric API download if you need it: https://modrinth.com/mod/fabric-api
- **The three mod files** from the table above. Get them from the **Releases** page of this project's GitHub
  repository (look for the attached `wpmc-bridge.exe`, `wpmc-0.0.1.jar` and `WaterparkBridge.dll`).
  If there is no release yet, build them from this source code: see [Building from source](README.md#build-and-run).

> Always use the three mod files from the **same** release together. Mixing old and new versions can stop them
> from connecting.

---

## 2. Install BepInEx into Waterpark Simulator

1. In Steam, right-click **Waterpark Simulator** → **Manage** → **Browse local files**. A folder opens. It contains
   `WaterparkSimulator.exe`. This is the **game folder**.
2. Open the BepInEx zip you downloaded. Select **everything inside it** (the `BepInEx` and `dotnet` folders,
   `winhttp.dll`, `doorstop_config.ini`, ...) and copy it into the game folder.
3. Open `doorstop_config.ini` in Notepad and make sure it says `ignore_disable_switch = true`. If it doesn't,
   change it and save. (This keeps BepInEx working when the game is started through Steam.)
4. **Start Waterpark Simulator through Steam** (the normal Play button) and wait until the main menu shows.
   **The first start takes a minute or two**, sometimes longer, with no window or a black screen while BepInEx
   prepares files. That's normal.
5. Close the game. Look in the game folder: there should now be a `BepInEx` folder with `LogOutput.log`,
   `config`, `interop` and `plugins` inside. If `LogOutput.log` exists, BepInEx works.

---

## 3. Create the Minecraft instance in Prism Launcher

1. Open Prism Launcher and click **Add Instance**.
2. On the left pick a Minecraft version: **26.3**.
3. On the right, under **Mod Loader**, tick **Fabric** and choose **0.19.5**.
4. Give it a name, e.g. `WaterparkSim`, and click **OK**.
5. Add Fabric API: right-click the new instance → **Edit** → **Mods** → **Download mods** → search for
   **Fabric API** → pick the version **for Minecraft 26.3** (`0.162.0+26.3`) → **Select mod for download** → **OK**.
6. Optional: give Minecraft more memory. Right-click the instance → **Edit** → **Settings** → **Java** → tick
   **Memory** and set the maximum to e.g. 8192 MB (only if your PC has plenty of RAM).

---

## 4. Put the mod files in place

1. **Minecraft mod:** in Prism, right-click the instance → **Folder** → open `minecraft\mods`.
   Copy `wpmc-0.0.1.jar` in there (next to the Fabric API jar).
2. **Waterpark mod:** open the Waterpark game folder again (Steam → right-click the game → **Manage** →
   **Browse local files**). Copy `WaterparkBridge.dll` into `BepInEx\plugins\`.
3. **Bridge:** put `wpmc-bridge.exe` in a folder you like, e.g. on your Desktop.

---

## 5. Start everything, in this order

1. **Bridge:** double-click `wpmc-bridge.exe`. A black window opens – leave it open while you play.
   - If Windows SmartScreen warns you, click **More info** → **Run anyway**.
   - If Windows Firewall asks, you can click Cancel: the bridge only talks to programs on your own PC.
2. **Minecraft:** in Prism, select the instance and click **Launch**. Wait until Minecraft has started
   (about a minute).
3. **Waterpark:** start it **through Steam** (Play button, or Steam's library). **Don't start
   `WaterparkSimulator.exe` directly** – see troubleshooting.

The order is the easiest to follow, but the mods retry by themselves, so a different order usually still works.
Always close the bridge window when you're done.

To quit: close both games, then close the bridge window.

## 6. Check that it works

Start everything as in step 5. When all three are running:

- The **bridge window** shows `listening on 127.0.0.1:47560` and then a `minecraft: connected ...` and a
  `waterpark: connected ...` line.
- The **Waterpark log** (`BepInEx\LogOutput.log` in the game folder) contains `wpmc plugin loaded` and
  `wpmc: connected to bridge on port 47560`.
- The **Minecraft log** (Prism: right-click the instance → **Folder** → `minecraft\logs\latest.log`) contains
  `wpmc: connected to bridge`.

Then load a park in Waterpark. Minecraft opens (or creates) a Minecraft world with the same name as the park
by itself – an empty "void" world, so you only stand on the park.

---

---

## 7. Basic controls

You play from the **Waterpark window**. Movement keys (WASD, Space, Shift...) go to Minecraft, which does the
walking and jumping; the park's floors and walls are solid for you.

| Key | What it does |
|---|---|
| **Right Alt** | Turns **Minecraft mode** on/off. On: the mouse wheel scrolls Minecraft's hotbar and **E** opens Minecraft's inventory. Off: wheel and E belong to Waterpark again. |
| **1–9** | Always select a Minecraft hotbar slot. |
| **T** / **/** | Opens Minecraft's chat / chat with a command. |
| **`** (the key left of 1) | Opens/closes Minecraft's settings (Options). |
| **F10** | Opens/closes Minecraft's Game Menu (pause screen). |

All of these keys can be changed in the config file (next section).

---

## 8. The config file

After the first start with the mod, BepInEx creates:

`<Waterpark game folder>\BepInEx\config\dev.wpmc.waterpark.cfg`

Open it in Notepad **with the game closed**, change a value, save, and start the game again.
Every setting has a comment explaining what it does and its default. Some useful ones:

| Setting | Default | What it does |
|---|---|---|
| `[MinecraftUI] ToggleKey` | RightAlt | Key that turns Minecraft mode on/off. |
| `[MinecraftUI] SettingsKey` | Backquote (`) | Key that opens Minecraft's settings. |
| `[MinecraftUI] GameMenuKey` | F10 | Key that opens Minecraft's Game Menu. |
| `[MinecraftUI] OverlayBelowGameUi` | true | Minecraft's HUD is drawn under Waterpark's own menus and UI. |
| `[Lighting] ReflectionScale` | 0.5 | Strength of the game's environment reflections (1 = the game's own). |
| `[Lighting] AmbientFloor` | 0.2 | Lifts the darkest lighting (0 = the game's own). |
| `[MinecraftWorld] PassableDoors` | true | Waterpark's swinging doors can be walked through in Minecraft. |
| `[MinecraftWorld] CarsBreakBlocks` | true | Cars break Minecraft blocks in their way. |
| `[Collision] Radius` | 40 | Metres of park collision sent to Minecraft around you. |
| `[Bridge] Port` | 47560 | Must match the bridge. |

---

## 9. Turning it off

- Waterpark: move `WaterparkBridge.dll` out of `BepInEx\plugins`. The game runs as before.
- Minecraft: remove `wpmc-0.0.1.jar` from the mods folder, or play another instance.
- Bridge: close its window.

---

## 10. Troubleshooting

**BepInEx doesn't load (no `BepInEx\LogOutput.log`, or no `wpmc plugin loaded` line in it)**
- Check that the BepInEx files are in the game folder itself, next to `WaterparkSimulator.exe` (not in a subfolder
  like `BepInEx-Unity.IL2CPP-win-x64-...`).
- Check that you used the **IL2CPP** Windows **x64** build.
- Open `doorstop_config.ini` and set `ignore_disable_switch = true`. Windows or other programs can leave a
  `DOORSTOP_DISABLE` setting behind that silently switches BepInEx off; this line makes BepInEx ignore it.
- Start the game through Steam, not by double-clicking the exe (see next item).

**"Steamworks" / Steam errors, or the game says Steam is not running ("Steamworks not initialized")**
Waterpark needs Steam to be running. Always start Waterpark through Steam. Starting `WaterparkSimulator.exe`
directly (or a shortcut to it) can cause this error, and it can also leave BepInEx switched off for the next
Steam launch. If that happened: close the game, check `ignore_disable_switch = true` in `doorstop_config.ini`,
restart Steam, and start the game from Steam again.

**The bridge doesn't connect (no "connected" lines in the bridge window)**
- Is the bridge window open? It must show `listening on 127.0.0.1:47560`. If it closed immediately, start it
  again and read the error.
- Port 47560 is the default for all three pieces. If you changed `[Bridge] Port` in the config, the bridge must
  use the same port.
- Another copy of the bridge may already be running: check the taskbar / Task Manager for `wpmc-bridge` and
  close extras.
- Make sure the jar, DLL and bridge exe come from the same release.
- Minecraft only connects once it has started; Waterpark only links once it is running. Give them a minute.

**Minecraft's mod doesn't load**
- In Prism, check that the instance uses **Fabric Loader 0.19.5** on **Minecraft 26.3**, and that both
  `wpmc-0.0.1.jar` and the Fabric API jar are in `minecraft\mods`.

**Where the logs are**
- Bridge: the text in its window.
- Waterpark mod: `<Waterpark game folder>\BepInEx\LogOutput.log`
- Minecraft mod: Prism → right-click the instance → **Folder** → `minecraft\logs\latest.log`

When reporting a problem, close both games first (so the logs are complete) and send both log files, plus what
you did and what you saw.
