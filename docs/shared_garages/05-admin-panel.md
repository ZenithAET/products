# Admin panel

![Admin overview](admin-overview.webp)

| Command | Opens |
|---------|-------|
| `/sgarage:manage` | The admin panel on the overview. |
| `/sgarage:add` | The panel on the add vehicle form, with the vehicle you sit in (or the closest one within 5 m) already read. |

Both need `group.admin`. Every action in the panel is checked again on the server.

## Overview

Counts of garages and vehicles (in garage, out, spawning), the latest activity and a list of problems:

- garages without spawn points,
- vehicles stuck spawning,
- vehicles of a garage that no longer exists,
- lot vehicles without a free slot,
- garages open to everyone (no job and no Discord role),
- garages without vehicles.

Click a problem to jump to the garage or the vehicles behind it.

## Garages

![Garage creator](admin-garages.webp)

All garages with their type, source, access, vehicle count and zone. Garages from `config.lua` are read only; garages made here are stored in the database and appear for every player at once, no restart needed.

**New garage** opens the creator:

1. Pick the type: zone, ped, target or parking lot.
2. Fill in the name, jobs, minimum grade, Discord roles and categories.
3. Place the points in the world. The panel hides and you walk:
   - `E` adds a point at your feet. Spawn points and slots also take the heading of your vehicle or character.
   - `Backspace` removes the last point.
   - `Enter` finishes.
   - `Esc` cancels.
4. For a lot, set the radius and the default vehicle switches.
5. Save.

Other actions on a garage: edit, teleport to it, delete and **Export Lua**. Export turns any garage, also an unsaved draft, into a `Config.Garages` entry you can paste into `config.lua`. A panel garage cannot reuse an id from `config.lua`.

Deleting a garage asks what happens to its vehicles: move them to another garage, or delete them with their logs.

## Vehicles

![Vehicles](admin-vehicles.webp)

Every garage vehicle with search and garage and state filters. Click a vehicle to open its sheet:

- **Details:** label, plate, minimum grade (with the real grade names of your framework), category, engine, body and fuel. Lot vehicles also have their slot and the per vehicle switches; each switch can follow the lot default or be on or off.
- **History:** the last actions on this vehicle.
- **Transfer** moves it to another garage.
- **Recall** brings a vehicle that is out back into the garage and removes it from the world.
- **Delete** removes it and its logs.

**Add vehicle** reads the vehicle you sit in (or the closest one within 5 m) with all its mods. Pick the garage, label, grade and category and save. A vehicle added to a lot is parked on the first free slot right away.

## Logs

![Logs](admin-logs.webp)

Every garage action with the vehicle, the player and the time. Search by player, action, plate or vehicle name, filter by garage and page through the results.