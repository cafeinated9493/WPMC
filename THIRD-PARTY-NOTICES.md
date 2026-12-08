# Third-party notices

## SkyCraft (MIT), https://github.com/chasmlol/SkyCraft

No SkyCraft source file was copied. The following were **adapted** from SkyCraft (commit
`bfcaf17`), so its notice is reproduced below:

- `protocol/wpmc_protocol.h`, `bridge/src/protocol.rs`: the 16-byte `InputEvent` layout
  (`u16 type, u16 code, i32 a, b, c`) and its key/mouse-button meanings (USB HID / SDL scancodes,
  buttons 1 L / 2 M / 3 R); the 40-byte collision triangle (`float v[9]; u32 flags`); the ideas of
  collision epochs, "a region message replaces everything in that region", and teleport seq/ack;
  Minecraft-space coordinates on the wire.
- `tools/fake_minecraft.py`, `tools/fake_waterpark.py`: the approach of scripted stand-in peers
  (SkyCraft's `tools/fake_skyrim.py`, `tools/fake_guest.py`); our code is new.
- `minecraft-mod/build.gradle`, `gradle.properties`: structure and version numbers follow
  SkyCraft's `fabric/` build files (which follow the Fabric example mod).

```
MIT License

Copyright (c) 2026 chasmlol

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Not included, used at build/run time

BepInEx (LGPL-2.1), HarmonyX (MIT), Il2CppInterop (LGPL-3.0), Fabric Loader / Fabric API
(Apache-2.0), Minecraft (Mojang EULA) and Waterpark Simulator (CayPlay) are not redistributed here.
