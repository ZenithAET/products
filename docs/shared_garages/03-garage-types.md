# Garage types

![Garages in the admin panel](admin-garages.webp)

Every garage has a type. Zone, ped and target garages open the garage menu; a lot has no menu, its vehicles stand parked in the world.

| Type | Players open it | Vehicles come out at | Parked back |
|------|-----------------|----------------------|-------------|
| `zone` | Inside a polygon zone | `spawnPoints` | Inside the zone |
| `ped` | At a ped (valet) | `spawnPoints` | Near the ped |
| `target` | At a point: a terminal, a sign, a door | `spawnPoints` | Near the point |
| `lot` | By walking up to a parked vehicle | Already standing on its slot | Inside `radius` around the slots |

## Zone

```lua
mrpd = {
    label = 'Mission Row PD',
    job = 'police',
    points = {
        vec3(425.1, -1003.2, 30.0),
        vec3(470.6, -1003.4, 30.0),
        vec3(470.4, -1032.8, 30.0),
        vec3(425.0, -1032.6, 30.0),
    },
    spawnPoints = {
        vec4(446.2, -1025.6, 28.3, 5.0),
        vec4(442.6, -1025.9, 28.4, 5.0),
    },
},
```

The menu opens inside the zone with `Config.Interaction`: a key prompt (`keypress`), an item in the ox_lib radial menu (`radial`) or the `/garage` command (`command`).

## Ped

```lua
pillbox = {
    type = 'ped',
    label = 'Pillbox Medical',
    job = 'ambulance',
    coords = vec4(299.1, -601.7, 43.3, 160.0),
    ped = { model = 's_m_m_paramedic_01', scenario = 'WORLD_HUMAN_CLIPBOARD' },
    spawnPoints = { vec4(294.6, -607.4, 43.3, 70.0) },
},
```

The ped is created only while a player is within 60 m, frozen and invincible.

## Target

```lua
courthouse = {
    type = 'target',
    label = 'Courthouse Garage',
    job = 'doj',
    requiredGrade = 2,
    coords = vec4(238.6, -410.3, 48.1, 70.0),
    radius = 1.5,
    spawnPoints = { vec4(232.1, -406.8, 47.9, 340.0) },
},
```

A point without a ped. Put it on a key box, a computer or a garage door.

Ped and target garages show a key prompt to a driver who pulls up next to them, since target menus do not work from inside a vehicle.

## Parking lot

```lua
mrpd_lot = {
    type = 'lot',
    label = 'Mission Row Parking Lot',
    job = 'police',
    radius = 25.0,
    slots = {
        vec4(446.2, -1025.6, 28.3, 5.0),
        vec4(442.6, -1025.9, 28.4, 5.0),
        vec4(438.9, -1026.3, 28.5, 5.0),
    },
    options = { locked = true, engine = false, frozen = true, invincible = true, warp = false },
},
```

- Lot vehicles stand parked on their slots as real server vehicles that every player sees. They are parked again on every resource start and whenever one is removed.
- A player with access looks at a vehicle and takes it. With `locked = false` sitting in the driver seat is enough.
- The driver parks it back by pressing `E` anywhere inside `radius`. The vehicle is saved and moved back to its own slot.
- Every vehicle owns one slot. A vehicle that is out keeps its slot reserved. Vehicles beyond the slot count are not parked; the overview lists them.
- Models of a lot are loaded on every client that comes within 450 m, so the parked addon vehicles are ready before the player sees them.

## Interaction providers

Ped, target and lot garages use `bridge/interact/client.lua`. `Config.Target` picks the provider:

| Value | Uses |
|-------|------|
| `'auto'` | ox_target when it is started, otherwise ox_lib. |
| `'ox_target'` | Target options on the ped, the point and the lot vehicles. |
| `'ox_lib'` | Proximity points with a key prompt. Works on foot and in vehicles. |

Start ox_target before this resource when `'auto'` should pick it. Every key prompt goes through one keybind, `epsilon_sharedgarage_open` (default `E`), which players can change in the FiveM key settings.