# Installation

## 1. Resource

1. Download `epsilon_sharedgarages` from your [Cfx.re portal](https://portal.cfx.re/assets/granted-assets) and put the folder in your resources. Do not rename the folder: the NUI and the exports use the resource name.
2. Start it after ox_lib, oxmysql, your framework and your keys resource:

```cfg
ensure ox_lib
ensure oxmysql
ensure qbx_core          # or qb-core / es_extended, nothing on standalone
ensure ox_target         # optional, before this resource so 'auto' can pick it
ensure qbx_vehiclekeys   # optional, or qb-vehiclekeys
ensure epsilon_sharedgarages
```

OneSync must be on.

## 2. Database

The tables are created on the first start, nothing has to be imported. The schema is also in `database.sql` if you prefer to run it yourself.

| Table | Holds |
|-------|-------|
| `shared_garages_vehicles` | Every garage vehicle: garage, plate, label, state, minimum grade, category, lot slot, switches, props and deformation. |
| `shared_garages_logs` | Every take, park and admin action, per vehicle and garage. |
| `shared_garages_garages` | Garages created in the admin panel. Garages from `config.lua` are not stored here. |

## 3. Framework

`Config.Framework` in `config.lua` picks the bridge. `'auto'` uses the first started one of qbx_core, qb-core and es_extended, and standalone when none is running.

| Value | Jobs and grades from |
|-------|----------------------|
| `'auto'` | Detected framework. |
| `'qbx'` | qbx_core |
| `'qb'` | qb-core |
| `'esx'` | es_extended |
| `'standalone'` | ACE groups (`group.<job>`) and Discord roles. See [Configuration](02-configuration.md#standalone-access). |

## 4. Admin permission

`/sgarage:manage` and `/sgarage:add` are restricted to `group.admin`. Every panel action checks the permission again on the server.

```cfg
add_principal identifier.fivem:1234567 group.admin
```

## 5. First test

1. The default config has one zone garage, `police_garage`. Give yourself the `police` job, or on standalone the `group.police` ACE.
2. Sit in any vehicle and run `/sgarage:add`. The panel opens on the add vehicle form with the vehicle already read. Pick the garage and save.
3. Walk into the garage zone and press `E`. The vehicle is in the list.
4. Take it, drive it, come back and press `E` from the driver seat to park it again.

## Updating

- Replace the whole folder, but keep your `config.lua`, `bridge/` changes and `server/discord.lua` and compare them with the new defaults in the changelog.
- New database columns are added on start; existing vehicles and garages stay.
- On start the server console lists newer releases and their changes when an update is available.