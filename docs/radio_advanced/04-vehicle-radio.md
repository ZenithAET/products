# Vehicle radio

![The vehicle head unit](vehicle-radio.webp)

Configured vehicles have a mobile radio (head unit) of their own. It is separate from the handheld: its own power, channel, volume and scan list, shared by everyone in the vehicle. No item is needed.

- `I` shows or hides the head unit. Voice stays connected while it is hidden.
- `Left Alt` talks on it. Only the control seats can talk; the other seats only listen.
- The radio is on when the vehicle spawns, so an empty patrol car with its doors open plays the channel out loud.
- From outside, stand at an open front door to use it (`OutsideAccess`).
- One person at a time can talk on a head unit; the next press gets a busy tone.

The head unit state (power, channel, volume, scan) is kept per model and plate. It survives a despawn and respawn of the same car for 30 minutes, but not a resource restart.

## config/vehicles.lua

| Key | Default | Meaning |
|-----|---------|---------|
| `Enabled` | `true` | Vehicle radios on or off. |
| `RequireJob` | `true` | Vehicle radio voice follows the radio type's job, like handhelds. `false`: anyone in the vehicle can listen and the control seats can talk. |
| `ControlSeats` | `{ -1, 0 }` | Seats that can talk and change channels (-1 driver, 0 front passenger). |
| `Animations.driver` / `Animations.passenger` | lewis@radio_anims | Seat animation and prop while talking, also used at the doors. The prop is the cabled hand mic `prop_radio_vehicle_mic`. |
| `MicCable.Enabled` | `true` | A cable from the hand mic to the dash while talking. Only the talker sees it; it is never networked. |
| `MicCable.MicOffset` | `vec3(-0.004, 0.0, -0.079)` | Cable end on the mic prop. |
| `MicCable.DashOffset` | `vec3(0.0, 0.45, 0.2)` | Cable anchor in the vehicle, from the vehicle origin (right, forward, up). |
| `MicCable.DashOffsets` | `{}` | Per spawn model anchor, overrides `DashOffset`, for example `police = vec3(0.0, 0.5, 0.25)`. |
| `MicCable.Slack` | `0.25` | Extra cable length in meters. |
| `MicCable.Rope` | radius `0.003`, dark gray | Cable thickness (`Radius`) and color (`Color`, ARGB). `nil` uses the GTA rope type `RopeType`. |
| `OutsideAccess.Enabled` | `true` | Use the head unit from outside at an open door. |
| `OutsideAccess.MaxDistance` | `1.0` | How close to the door point the player must stand. |
| `OutsideAccess.Points` | driver and passenger door | Door points: seat bone, door index, side, offset. |
| `Vehicles` | `lspd`, `lssd`, `demo_mobile` | Vehicle radio types (below). |

## Vehicle radio types

Each entry in `Vehicles` binds a list of vehicle models to a channel plan.

Linked to a radio type from `config/radios.lua` (recommended). The head unit gets the same zones, channels, job and digital setting as the handhelds of that type:

```lua
lspd = {
    label = 'LSPD Mobile',
    model = 'vehiclenormal',                         -- head unit layout (models/_VEHICLE/<model>)
    models = { 'police', 'police2', 'police3', 'police4', 'polmav' },
    type = 'lspd',                                   -- radios.lua key
},
```

With its own zones, not linked to `radios.lua`:

```lua
taxi_mobile = {
    label = 'Taxi Mobile',
    model = 'vehiclenormal',
    models = { 'taxi' },
    job = 'taxi',                                    -- optional, nil = anyone
    digital = false,
    zones = {
        {
            name = 'MAIN',
            channels = {
                { name = 'DISPATCH', frequency = 451.0250, description = 'TAXI DISPATCH', priority = true },
            },
        },
    },
},
```

| Field | Meaning |
|-------|---------|
| `label` | Name of the head unit. |
| `model` | Head unit layout folder in `models/_VEHICLE/` (`vehiclenormal`). |
| `models` | Vehicle spawn names that get this radio. A model should only be in one entry. |
| `type` | `radios.lua` type to take the channel plan from. |
| `zones` | Own channel plan, same format as `radios.lua`. Used instead of `type`. |
| `job` / `digital` | Only for own zones; linked types use the radio type's values. |
| `power` | `false`: the head unit starts switched off. |
| `volume`, `zoneIndex`, `channelIndex` | Starting volume and channel of a new vehicle. |

Helicopters (vehicle type heli) use the helicopter voice profile with rotor noise in the transmission, also when a handheld is keyed in the cabin.