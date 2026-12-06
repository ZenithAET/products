# Overview

![The garage menu](garage-menu.webp)

Shared Garages gives every department one fleet that all of its members share. Vehicles belong to a garage, not to a player: an officer takes a patrol car, drives the shift and parks it back, and the next officer finds it with the same damage, fuel and mods. Supervisors see who took which vehicle and when, and staff manage everything from an in game panel.

## Why use it

- **One fleet per department.** Police, sheriff, EMS, fire, government or any job. Each garage has its own job, minimum grade and vehicle categories.
- **Four garage types.** A zone, a ped valet, a target point on a terminal or a door, or a parking lot where the cars stand parked on their own slots and are taken by walking up to them.
- **Vehicles keep their state.** Props, plate, fuel, dirt, engine, body and tank health and body deformation are saved when a vehicle is parked and restored when it is taken again.
- **Grade locks.** Each vehicle has a minimum grade, so cadets keep to patrol cars and the interceptors stay with the senior officers.
- **Full history.** Every take, park, edit, recall and transfer is logged with the player and the time, per vehicle and per garage.
- **Built in admin panel.** Create garages in game, place corners, spawn points and slots at your feet, add vehicles from the world, edit, transfer, recall and delete them, and export any garage as Lua.
- **No restart needed.** Garages made in the panel are live for every player at once.
- **Server authority.** The server checks the job, the grade, the distance to the garage and the vehicle state on every action. Clients cannot spawn, park or rename vehicles they should not touch.
- **Open where it matters.** Config, framework, keys and interaction bridges are open source.

## Requirements

- OneSync
- [ox_lib](https://github.com/overextended/ox_lib/releases)
- [oxmysql](https://github.com/overextended/oxmysql/releases)
- Framework (auto detected): qbx_core, qb-core, es_extended or standalone (ACE groups and Discord roles)
- Optional: ox_target, qbx_vehiclekeys or qb-vehiclekeys

## How it works

- **Garages** come from `config.lua` or from the admin panel. Panel garages are stored in the database and sent to every client right away.
- **Vehicles** live in `shared_garages_vehicles`. A vehicle is `In-Garage`, `Spawning` or `Out`. Only one player can take a vehicle; the state changes in one database update, so two players pressing at the same time cannot both get it.
- **Spawning** is done on the server. Before a vehicle is created, the requesting player and everyone close by load its model, so addon vehicles do not vanish when a nearby player has not streamed them yet.
- **Parking** saves the vehicle the driver sits in, back into the garage it came from. A vehicle can only be parked at its own garage.
- **Access** is checked with the framework job and grade, an ACE group on standalone servers, or Discord roles.