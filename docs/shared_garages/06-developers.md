# Developers

The bridges in `bridge/`, `config.lua`, `shared/garages.lua` and `server/discord.lua` are open source. Change them to fit your server.

## Vehicle keys

`bridge/server.lua` gives and takes keys in two functions. qbx_vehiclekeys and qb-vehiclekeys are detected; with neither started nothing happens. For another keys resource, replace the body of these two functions:

```lua
---@param source number
---@param data table { vehicle, plate, skipNotification }
function Bridge.GiveKeys(source, data)
    exports.my_keys:GiveKeys(source, data.plate)
end

function Bridge.RemoveKeys(source, data)
    exports.my_keys:RemoveKeys(source, data.plate)
end
```

`data.vehicle` is the server vehicle entity. Keys are given when a vehicle is spawned or taken from a lot, unless the vehicle's `keys` switch is off, and removed when it is parked.

## Spawn hook

`Bridge.VehicleSpawned(data)` in `bridge/server.lua` runs on the server after every successful spawn. Use it for dispatch tracking, temporary blips, fuel, logs or anything else that should know about a new garage vehicle.

```lua
function Bridge.VehicleSpawned(data)
    exports.my_dispatch:TrackUnit(data.source, data.netId, data.plate)
end
```

| Field | Meaning |
|-------|---------|
| `source` | Player that took the vehicle. |
| `vehicle` / `entity` | Server vehicle entity. |
| `netId` / `networkId` | Network id. |
| `id` / `vehicleId` | Shared garage vehicle id. |
| `garageId`, `garage` | Garage id and `{ id, label, job, requiredGrade }`. |
| `plate`, `model`, `vehicleType` | Plate, model hash and FiveM vehicle type. |
| `coords` / `spawnCoords` | Spawn position (`vec4`). |
| `props` / `mods` / `properties` | Saved ox_lib vehicle properties. |
| `deformation` | Saved deformation, when enabled. |
| `vehicleData`, `row` | Processed and raw database row. |
| `playerName` | Character or player name, resolved on the server. |
| `request` | The original spawn request. |

## Framework bridge

`bridge/server/<framework>.lua` and `bridge/client/<framework>.lua` hold the framework calls: player data, job and grade checks, notifications, character names and job grade labels (`Bridge.GetJobGrades`, used by the grade selector in the panel). To support another framework, copy the closest file, adapt it and add it to the list at the top of `bridge/server.lua` and `bridge/client.lua`.

## Interaction providers

`bridge/interact/` holds one file per provider (ox_target, ox_lib). A provider implements `Interact.AddEntity`, `Interact.AddPoint` and `Interact.AddVehicle`. To support another target resource, copy `bridge/interact/ox_target.lua`, adapt the exports and add it to the `providers` table in `bridge/interact/client.lua`.

## Deformation exports

Body deformation is saved with every vehicle. The helpers are exported for other resources.

Client:

```lua
local points = exports.epsilon_sharedgarages:GetVehicleDeformation(vehicle)
exports.epsilon_sharedgarages:SetVehicleDeformation(vehicle, points, function() end)
local offsets = exports.epsilon_sharedgarages:GetDeformationOffsets(vehicle)

-- After a repair, so the dents are not restored on the next spawn
exports.epsilon_sharedgarages:FixVehicleDeformation(vehicle)
```

Server:

```lua
exports.epsilon_sharedgarages:FixVehicleDeformation(vehicle)
```

The client `FixVehicleDeformation` asks the server to clear it. The server accepts it from the vehicle's owner or a player within 10 m, for example a mechanic.

## State

- `GlobalState.SharedGarageDefs`: garages created in the panel, merged into `Config.Garages` on every client.
- `GlobalState.SharedGarageUpdate`: `{ garageId }` whenever a garage's vehicles change; open menus refresh from it.
- `GlobalState.SharedGarageLotModels`: models parked on each lot, used to load them before players arrive.

## Database

| Column (`shared_garages_vehicles`) | Meaning |
|------------------------------------|---------|
| `id` | Vehicle id. |
| `garage_id` | Garage id from `config.lua` or the panel. |
| `plate`, `label` | Plate (up to 8 characters) and display name. |
| `state` | `In-Garage`, `Spawning` or `Out`. |
| `min_grade`, `category` | Grade lock and menu category. |
| `slot`, `options` | Lot slot and per vehicle switches (JSON). |
| `props`, `deformation` | Saved vehicle properties and dents (JSON). |

Write to these tables only while the resource is stopped, or use the admin panel; the resource keeps the state of vehicles that are out in memory.