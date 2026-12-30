# Verifying Sit

## Behavioral reference

The reference is [bl4ckscor3's Forge 1.20.1-1.3.5](https://www.curseforge.com/minecraft/mc-mods/sit/files/5378497). The [same author's Fabric 1.20.1-27](https://www.curseforge.com/minecraft/mc-mods/sit-fabric/files/5378501) provided a second comparison. The original author's [license](https://github.com/bl4ckscor3/Sit/blob/519b419d066b734eb2418edd87d04611c79d794d/LICENSE) is MIT, copyright 2022 bl4ckscor3.

| Reference file | SHA-256 |
| --- | --- |
| Forge 5378497 | `e036518b740ab399e153241d73919d9650bb9d8ba0d205a32f5995a69468c6bc` |
| Fabric 5378501 | `2f1b21fa489aa53082575d8e92cc99e1c6f7f62022c5016db5c378eea9721dc8` |

The Blood implementation was written from public descriptions, configuration metadata and black-box tests. No original mod code, classes or graphics were used. Both files were hashed, then exercised on isolated Minecraft 1.20.1 servers with a scripted protocol client. The client sent block-use and dismount inputs. Server passenger updates and positions distinguished a real mount from a successful-looking click. These are packet tests, so they also cover inputs a stock client would normally suppress.

Each reference ran 43 cases at the default setting and 10 at zero. The Forge server also ran 27 boundary cases at one block. Observations included both treads, stair directions, inverted and double shapes, face, held items, headroom, position, occupancy of neighboring bed cells, reach, and return position. At block Y=64 the Forge rider's feet were at about 63.900075 and Fabric's at about 63.90075. Sit targets 63.9 on Marrow. On a normal-sized Minecraft player this puts the first-person camera at 65.52.

### Deliberate differences

- The [current description](https://www.curseforge.com/minecraft/mc-mods/sit) includes half beds. Neither 1.20.1 reference mounted our isolated red-bed head or foot. This port supports them as an extension. It accepts an unoccupied head or foot only when the other space is loaded and air.
- The older servers accepted some airborne and offhand-only use packets. Sit requires a grounded, eligible player using the main hand and checks a top-face ray against the actual interaction range. An item in the offhand is fine.
- The reference returned the player to their starting coordinates even when that space had been filled. Sit checks collision boxes, floor height and chunk availability before restoring a position. Its standing-volume check assumes a normal-sized player. Dynamic modded shapes and custom hazards may differ from their registered collision data.
- Breaking or obstructing a seat in the reference did not immediately eject our test rider. This port ends invalid rides promptly and skips return teleports on death, disconnect and dimension changes. A teleport into another block column without sneaking also keeps its destination. The API cannot distinguish every move inside the seat column from a dismount. On reconnect, Minecraft chooses a standing location. There is no persistent reservation.

## Tick handling

A seat has no production rate, countdown or offline progress to replay. A simulated tick scheduler would add work without advancing a ride. Each click, leave, death, committed break and chunk unload has a direct hook. A normal sneak dismount and some changes to vanilla blocks have no dedicated callback. Each server tick checks just the currently reserved seats, including pending or retiring vehicles. A missing reservation list returns immediately. No scan of all players, loaded blocks, or chunks is required. No catch-up work occurs on a time jump.

The two-tick grace period covers asynchronous spawn and mount delivery. A rejected command does not consume the click. A mount accepted by the command queue can still fail later, in which case the unconfirmed vehicle is retired without teleporting the player. The last release drops the per-server state.

## Coverage

Use the suite names below to distinguish live Minecraft observations from modeled cases. All Minecraft checks use 26.4.1 with Marrow 0.3.25. The test identities and disposable worlds are generated for each run. Test saves and player data stay private. The public gallery uses a separate disposable game.

| Case | What it checks |
| --- | --- |
| `play` | Real top clicks, slab, both stair treads, server position, first-person camera, third-person screenshots, Shift, block removal, new obstruction and reuse. |
| `guard` | Held items, offhand item, crouching, side clicks, blocked seats, top and double slabs, upside-down stairs, full cubes, reach on either side of the default boundary, dirt path return, blocked return, waterlogging and a ceiling two blocks up. |
| `bed` | Complete bed left to vanilla, isolated foot and head, bed height, dismount and completion of a bed under a rider. |
| `zero` | A separate zero-reach config, a distant rejection and mounts while standing on the slab, each stair tread and the bed half. |
| `multiplayer` | Two simultaneous clients and a dedicated server. The observer sees the rider, loses a contested seat, takes it after disconnect, stays seated across the other's rejoin, then dismounts. Both riders save while mounted. The same block can be reused and broken. |
| `lifecycle` | Survival mount, creative mining by another player, freeze, one step, resume, Nether transfer, same-world teleports, reuse and death. |
| Separate compatibility fixture | A second disposable Marrow mod registered `seatcheck:ledge` with `BlockBase.Slab` and `seatcheck:riser` with `BlockBase.stairs("minecraft:stone")`. Real clicks mounted both lower shapes, rejected a top slab and left no vehicle after dismount. The fixture used vanilla model IDs. It is excluded from the port. |

The two-client save test distinguished chunk storage from player storage. The saved pig appeared in an entity region, the ridden vanilla minecart appeared in `RootVehicle`, and no Sit anchor was found in either location. The server confirmed each Sit passenger remained mounted after the flush. A separate two-boot server check tests whether a placed slab and stair survive a JVM restart without restoring a vehicle. It runs without players.

The 19 Blood tests use pure rules and SimHost. They cover the vehicle definition, 8,192 randomized reach comparisons, 128 repeated seat lifecycle cases, simultaneous seats, blocked sight lines, movement and hand restrictions, permission denial, custom block tags and classes, missing chunks, explicit chunk unload, failed writes, a rejected delayed mount and retry of a failed cleanup. Fault injection, permission denial and chunk unload were tested in the simulator. The generic Marrow item-conservation fuzzer discovered **zero** custom blocks in this mod, so it supplies no gameplay coverage for Sit.

## Reproduce locally

The [README](README.md) has the standalone build commands. To run Blood lint, tests and microbenchmarks directly, use a temporary copy of the matching SDK. The commands below use Bash and GNU sed. They leave the SDK and the source checkout unchanged.

```bash
set -eu
stage=$(mktemp -d)
cp -R "$MARROW_SDK"/{packages,kits,examples,cli,workspace.blood} "$stage"/
mkdir "$stage/sit"
cp -R src tests lib.blood marrow.blood "$stage/sit"/
sed 's|\["marrow.blood"\]|["sit/marrow.blood"]|' package.blood > "$stage/sit/package.blood"
sed -i '/members: \[/a\        "sit",' "$stage/workspace.blood"
(
  cd "$stage"
  blood check marrow_sit
  blood lint marrow_sit
  blood test marrow_sit
  blood bench --samples 7 --warmup-ms 100 --min-ms 80 sit
)
```

The benchmark uses the SDK's SimHost. It times the real idle hook and a reference that checks the vehicle field of 32 online players in a quiet world. The occupied case uses one seated player and one bystander. SimHost includes service-dispatch overhead. The results do not measure server TPS, client FPS or scheduler overhead.

One local Linux run with Blood 0.0.26 and the settings above gave these timings on a shared machine. Host contention varies between runs.

| SimHost case | Median per iteration | 95th percentile |
| --- | ---: | ---: |
| Idle hook, 32 players | 1.176 µs | 1.500 µs |
| Reference scan, 32 players | 36.970 µs | 37.827 µs |
| Active hook, one rider | 6.964 µs | 8.318 µs |

## Replay the Minecraft cases

The [scenario files](tests/scenarios) in the source checkout are plain JSON with a separate zero-reach configuration file. Use disposable worlds with cheats enabled. The scenarios place blocks, teleport their test players, modify time and may kill a test player. Never replay these commands in a shared world.

The examples below assume access to a configured `marrow-fleet` installation. Set `HOSTS` to the target alias or aliases. Use a Linux client for config staging and multiplayer. Build separately for each CPU target by passing the source checkout to fleet. Keep artifacts outside the checkout.

### Single-player

These cases use real mouse and keyboard events. The synthetic commands set up the world and print a unique marker only after a server-side condition succeeds. Require **every** marker in addition to a passing driver report. An input step completing on its own cannot prove that a player sat down.

```bash
set -euo pipefail
base=tests/scenarios
for suite in play guard bed zero; do
  file="$base/$suite.json.txt"
  marrow e2e --validate --strict-input --scenario "$file"
  checks=()
  while read -r marker; do
    checks+=(--expect-log "$marker")
  done < <(grep -oE 'run say SIT_[A-Z_0-9]+' "$file" | cut -d' ' -f3)
  if [[ "$suite" == zero ]]; then
    checks+=(--mod-config "$base/zero.bcfg.txt=marrow-sit.bcfg")
  fi
  marrow-fleet run --marrow-runtime 0.3.25 --hosts "$HOSTS" --mod "$PWD" \
    --kind client --scenario "$file" --timeout 620 --out-dir "$(mktemp -d)" \
    --schedule queue --max-concurrency 1 --expect-log 'Sit initialized' "${checks[@]}"
done
```

The driver checks nonblank screenshots where requested, dropped commands and error logs. Synthetic clients may lack profile and Realms access. Separately review all logs for new errors and inspect the camera and third-person screenshots.

### Two clients on a dedicated server

Each client has its own script. The barriers synchronize clicks, disconnection, reconnection and observation. The multiplayer case needs a fleet version with on-disk saved-entity assertions. Those assertions flush the world and inspect player `RootVehicle` and entity regions. A saved pig and a ridden minecart act as positive controls.

```bash
set -euo pipefail
for suite in multiplayer lifecycle; do
  dir="tests/scenarios/$suite"
  marrow-fleet run --marrow-runtime 0.3.25 --hosts "$HOSTS" --mod "$PWD" \
    --kind multiplayer --mp-width 800 --mp-height 450 --timeout 620 \
    --client "SeatOne=$dir/SeatOne.json.txt" --client "SeatTwo=$dir/SeatTwo.json.txt" \
    --out-dir "$(mktemp -d)" --schedule queue --max-concurrency 1 \
    --server-expect-log 'Sit initialized' --server-forbid-log BAD_REJOIN \
    --server-forbid-log TRAP_ --server-forbid-log QUARANTINE \
    --server-forbid-log SVC_ERR_ --server-forbid-log CMD_EXEC_FAIL \
    --server-forbid-log ENTITY_SPAWN_FAIL --server-forbid-log ENTITY_DESPAWN_FAIL \
    --server-forbid-log ENTITY_MOUNT_FAIL
done
```
