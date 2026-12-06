# Configuration

Everything is in `config.lua`. Garages can be written there or created in game with the [admin panel](05-admin-panel.md); the panel can export any garage as Lua for this file.

## General

| Key | Default | Meaning |
|-----|---------|---------|
| `Debug` | `false` | Extra console output, for example when a garage vehicle that is out disappears from the world. |
| `Framework` | `'standalone'` | `'auto'`, `'standalone'`, `'qbx'`, `'qb'` or `'esx'`. See [Installation](01-installation.md#3-framework). |
| `RestockAfterStart` | `true` | On resource start every vehicle that is `Out` or stuck `Spawning` goes back to `In-Garage`. |
| `WarpInVehicle` | `false` | Menu garages put the player in the driver seat after spawning. |
| `SaveDeformation` | `true` | Save and restore body deformation (dents) with the vehicle. |
| `LogDateFormat` | `'%d.%m.%Y %H:%M'` | Date format of the logs, Lua `os.date` style. |
| `Interaction` | `'keypress'` | How zone garages open: `'keypress'` (key prompt inside the zone), `'radial'` (ox_lib radial menu item) or `'command'` (`/garage`). |
| `Target` | `'auto'` | Provider for ped, target and lot garages: `'auto'`, `'ox_target'` or `'ox_lib'`. See [Garage types](03-garage-types.md#interaction-providers). |
| `SpawnPointClearRadius` | `3.0` | A spawn point counts as blocked while any vehicle is inside this radius. Not in the file by default; add it to change it. |
| `Garages` | one police zone | The garages, below. |

## Garages

Each entry in `Config.Garages` is one garage. The key is the garage id: it is saved with every vehicle, so do not rename it once vehicles are in it.

```lua
Garages = {
    police_garage = {
        label = 'Police Garage',
        job = 'police',
        requiredGrade = 0,
        categories = {
            { id = 'patrol', label = 'Patrol' },
            { id = 'interceptor', label = 'Interceptor' },
            { id = 'utility', label = 'Utility' },
        },
        points = {
            vec3(2763.3186, 4758.4668, 47.1715),
            vec3(2847.6816, 4776.7295, 47.3556),
            vec3(2821.9485, 4834.9668, 47.2149),
            vec3(2744.1084, 4816.8721, 47.3678),
        },
        spawnPoints = {
            vec4(2794.0, 4796.5, 47.2, 90.0),
        },
    },
},
```

| Field | Types | Meaning |
|-------|-------|---------|
| `type` | all | `'zone'` (default), `'ped'`, `'target'` or `'lot'`. See [Garage types](03-garage-types.md). |
| `label` | all | Name shown in the menu, the panel and the logs. |
| `job` | all | Job name, or a list of job names. On standalone the ACE group name: `'police'` checks `group.police`. |
| `requiredGrade` | all | Lowest job grade that can open the garage. Each vehicle can ask for a higher grade. |
| `discord` | all | Optional list of Discord role ids. When set, any of these roles opens the garage and `job` is not checked. |
| `categories` | menu | Filter chips in the menu. A vehicle's category must match one of the ids; vehicles without a category show under General. |
| `points` | zone | Polygon corners (`vec3`). The menu opens inside it. |
| `spawnPoints` | zone, ped, target | Where vehicles are spawned (`vec4`, the fourth value is the heading). The first free point is used. |
| `coords` | ped, target | `vec4` position of the ped or the target point. |
| `ped` | ped | `{ model = 's_m_y_valet_01', scenario = 'WORLD_HUMAN_CLIPBOARD' }`. The scenario is optional. |
| `radius` | target, lot | Target point radius (default `1.5`) or the lot area around the slots where vehicles are parked back (default `25.0`). |
| `slots` | lot | Parking slots (`vec4`). Each lot vehicle owns one slot. |
| `options` | all | Vehicle switches, below. |

### Vehicle switches

Every garage has defaults for these switches and every vehicle can override each one in the panel. Menu garages only use `keys`; lots use all of them.

| Switch | Default | Meaning |
|--------|---------|---------|
| `keys` | `true` | Give vehicle keys when the vehicle is spawned or taken. Keys are always taken back when it is parked. |
| `locked` | `true` | A parked lot vehicle stays locked until it is taken. When off, sitting in the driver seat takes it; players without access are removed from the seat. |
| `engine` | `false` | The engine keeps running while the vehicle stands parked. |
| `frozen` | `true` | A parked vehicle cannot be pushed. |
| `invincible` | `true` | A parked vehicle takes no damage. |
| `warp` | `false` | Taking a lot vehicle puts the player in the driver seat. |

## Standalone access

With `Framework = 'standalone'` a garage's `job` is an ACE group. Write the plain job name, the resource adds `group.` itself:

```lua
job = 'police', -- checks group.police
```

Give the group to players in `server.cfg`:

```cfg
add_ace group.police group.police allow
add_principal identifier.fivem:1234567 group.police
```

Or grant the ACE to one player directly:

```cfg
add_ace identifier.fivem:1234567 group.police allow
```

Standalone has no grades: a player with the group passes every grade check.

## Discord roles

Garages can be opened by Discord role instead of by job. This works with every framework.

1. Create a bot in the [Discord developer portal](https://discord.com/developers/applications) and invite it to your server. It needs to see members; turn on the Server Members intent.
2. Open `server/discord.lua` and fill in `BotToken` and `GuildId`. This file is server only, the token never reaches a client.
3. Add the role ids to the garage:

```lua
discord = { '123456789012345678', '234567890123456789' },
```

The player needs a Discord account linked in FiveM (a `discord:` identifier). Roles are cached for `CacheMs` (60 seconds by default), so a new role can take a minute to count.

## Language

The resource uses the ox_lib locale (`setr ox:locale en`). English and Turkish ship in `locales/`; copy `en.json` to add another language.