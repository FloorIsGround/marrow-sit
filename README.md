# Sit for Marrow

An unofficial, independent Blood port of [Sit by bl4ckscor3](https://www.curseforge.com/minecraft/mc-mods/sit) for **Minecraft 26.4.1** and **Marrow 0.3.25**.

Stand on the ground, leave your main hand empty and right-click the top of a bottom slab or upright stair. Either tread works. Press the normal dismount key (Shift by default) to get back up. A single unoccupied bed half works if the missing half's space is air. Complete beds retain normal Minecraft behavior.

One person can use a seat at a time. The block immediately above it must be air. Sneaking, flying, swimming, sleeping, already riding and spectator mode prevent sitting. Vanilla reach, line of sight and permission checks still apply.

When you use the dismount key, you return to your previous position if it still supports a standing player. Otherwise Sit tries the seat, the floor beneath it, then the four neighboring columns. If none is safe, it leaves the game's dismount in place. Breaking or replacing the block, blocking the seat or completing the bed also ends the ride.

<!-- release-gallery -->
![A player sitting on a spruce slab between two log armrests.](docs/media/bench.png)

[Download 0.1.0](https://github.com/FloorIsGround/marrow-sit/releases/tag/v0.1.0) · Install on both client and server · [Release checks](release/README.md)

<!-- /release-gallery -->

## Install

Use a Marrow 0.3.25 SDK and runtime with [Blood 0.0.26](https://github.com/anomalyco/blood/releases/tag/v0.0.26). Supply the same mod to both sides of a multiplayer game. For a local build, run these commands from the checkout with the matching `marrow` and `blood` executables on your path and `MARROW_SDK` set to the SDK directory.

```sh
marrow check . --strict-wiring --sandbox --blood
marrow test .
marrow pack . -o ../dist
marrow fuse . --compile --release --sandbox --mc 26.4.1 -o ../sit.clot
```

The pack command produces a source archive. The fused clot is a compiled pack for the target platform. For a larger pack, include the unpacked source directory when fusing it. See the [Marrow release](https://github.com/MarrowMC/marrow/releases/tag/v0.3.25) for the loader and toolchain.

## Server configuration

To change reach, create `config/marrow-sit.bcfg` in the game directory of the server or single-player host. The default is four blocks.

```ini
block_reach_distance = 4
```

Use an integer from 0 through 1000. Zero requires standing on the selected surface. Positive values limit the difference in block coordinates along **each** axis. They never grant extra vanilla interaction range. Missing or malformed values fall back to 4. The Fabric spelling `blockReachDistance` is accepted when the primary key is absent.

## Compatibility

Sit uses one small, model-free Marrow vehicle per rider. Minecraft handles the pose, camera, other players' view and dismount binding. The vehicle has no saved data, gravity, AI, collision response or item. Sit leaves the block unchanged. It keeps rider IDs and return coordinates in server memory only for the lifetime of the ride.

Compatible modded blocks need the same state properties as vanilla (`type=bottom` or `half=bottom`) plus a matching slab or stair tag, class name or identifier suffix. Blocks with bespoke state or interaction systems may need separate support. No third-party textures, models, scripts or binaries are bundled.

See [behavior and verification](https://github.com/FloorIsGround/marrow-sit/blob/main/VERIFYING.md) for the reference versions, measured differences, test procedures and limitations.

## License and credit

The port is [MIT licensed](LICENSE). Credit for the original [Sit](https://github.com/bl4ckscor3/Sit) goes to bl4ckscor3. Its [MIT notice](LICENSE-Sit) is retained separately. This project is independent of the original author, MarrowMC, Mojang and Microsoft.
