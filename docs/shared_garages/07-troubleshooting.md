# Troubleshooting

## The garage does not open

- Check the job: `job = 'police'` must match the framework job name. On standalone write `'police'`, not `'group.police'`, and give the player the `group.police` ACE.
- Check `requiredGrade` against the player's grade.
- With `discord` set, the job is not checked at all. The bot token and guild id in `server/discord.lua` must be filled in and the player needs a linked Discord account.
- Zone garages: the player must stand inside the polygon. With `Interaction = 'command'` there is no key prompt, use `/garage`.

## "No spawn points available!"

Every spawn point has a vehicle within `SpawnPointClearRadius` (3 m). Move the cars away, or add more `spawnPoints`.

## A vehicle shows Out but nobody has it

The vehicle was lost while out, for example after a crash of the player's game. Open the admin panel, find it in Vehicles and press **Recall**. With `RestockAfterStart = true` every vehicle that is out returns to its garage on the next resource start.

## A vehicle disappears right after it is taken

FiveM hands a new vehicle to a nearby player's game to create it. A game that has not loaded an addon model yet cannot create it. The resource loads the model on every nearby player before spawning, so this should not happen; if it still does:

- Make sure the model is streamed and its spawn name is right. Spawning it with your own spawn command near another player is a quick test.
- Turn on `Config.Debug` and watch the server console. It prints the vehicle id when a garage vehicle that is out is removed from the world.
- Check that no other resource deletes vehicles nearby (anti cheat, vehicle cleanup scripts).

## A vehicle cannot be parked

- Park it at the garage it came from, within 30 m, from the driver seat.
- Lot vehicles: drive inside `radius` around the slots.
- A vehicle that is not a garage vehicle (a personal car) is never parked into a shared garage.

## Parked lot vehicles are missing

- A lot only parks vehicles that have a slot. Add slots in the admin panel or `config.lua`.
- Vehicles that are out keep their slot; they come back when they are parked.
- The overview lists lot vehicles without a slot and vehicles of garages that no longer exist.

## Keys are not given

qbx_vehiclekeys and qb-vehiclekeys are detected when they are started before this resource. Other keys resources need the two functions in `bridge/server.lua`, see [Developers](06-developers.md#vehicle-keys). Check the vehicle's `keys` switch in the panel.

## The admin panel does not open

`/sgarage:manage` needs `group.admin`:

```cfg
add_principal identifier.fivem:1234567 group.admin
```