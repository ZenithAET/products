# Radios and channels

## Radio types

![Zone select on the CLT-8000: CENTRAL, SOUTH, WEST, VINEWOOD](radio-zones.webp)

`config/radios.lua` holds one entry per radio type. The key (`lspd`, `lssd`) is the type id used by `/giveradio`, `/setradio` and the vehicle radio config.

```lua
lspd = {
    label = 'EPS3000 Model 2',   -- item label and radio name
    model = 'blackmodel2',       -- handheld model (models/_PORTABLE/<model>)
    job = { 'police' },          -- jobs allowed to use it (string or list)
    digital = true,              -- P25-style digital voice on every channel
    zones = {
        {
            name = 'CENTRAL',
            channels = {
                { name = 'MISSION', frequency = 506.7375, description = 'MISSION ROW PATROL', priority = true },
                { name = 'TAC-1', frequency = 507.1125, description = 'CENTRAL TAC 1', digital = false },
            },
        },
    },
},
```

| Field | Meaning |
|-------|---------|
| `label` | Name shown on the item and the radio. |
| `model` | Handheld model id (see below). Defaults to `blackmodel2`. |
| `job` | A job name or a list of job names. `nil` or `false`: anyone can use it. Checked on the server when the radio is used and before every transmission. Standalone has no jobs, so every type is open there. |
| `digital` | `true`: every channel of this type uses digital voice. A channel can override it. |
| `talkerId` | `false` hides the talker ID on this type's radios. Default: shown when `Voice.TalkerId.Enabled` is on. |
| `individualCall` | `true`: this type can make and take individual (private) calls. On for `lspd` and `lssd`. |
| `zones` | List of zones; each zone has a `name` and a list of `channels`. |

Channel fields:

| Field | Meaning |
|-------|---------|
| `name` | Short name on the screen (keep it under about 10 characters). |
| `frequency` | The channel's identity. Two radios on the same frequency hear each other, even across radio types. |
| `description` | Long name shown on the screen and in the overlays. |
| `priority` | Marks the zone's priority channel. The first one becomes priority 1 in the default scan list. |
| `digital` | Overrides the type's `digital` for this channel. |

Frequencies are compared to two decimals: 506.7375 and 506.7400 are the same channel. Give separate channels frequencies that differ in the first two decimals.

## Shared channels between departments

Put the same frequency in both radio types and their users talk to each other. Example: an interop channel on LSPD and LSSD radios:

```lua
-- in lspd zones and in lssd zones
{ name = 'MUTUAL', frequency = 460.0250, description = 'MUTUAL AID' },
```

## Handheld models

| Model id | Name | Water resistant | Battery (on / transmitting) |
|----------|------|-----------------|-----------------------------|
| `blackmodel1` | CLT-6000 | no | about 7.9 h / 5.1 h |
| `blackmodel2` | EPS3000 Model 2 | no | about 14.6 h / 9.3 h |
| `orangemodel1` | CLT-3000XR Model 1 | no | about 7.9 h / 5.1 h |
| `orangemodel2` | CLT-3000XR Model 2 | no | about 14.6 h / 9.3 h |
| `yellowmodel1` | CLT-3000XE Model 1 | no | about 7.9 h / 5.1 h |
| `yellowmodel2` | CLT-3000XE Model 2 | no | about 14.6 h / 9.3 h |
| `yellowmodel3` | CLT-8000 | yes | about 7.9 h / 5.1 h |

Battery times are for a radio that is on the whole time, from 100 % to 0 %.

Each model folder (`models/_PORTABLE/<model>/`) contains:

| File | Purpose |
|------|---------|
| `data.json` | Name, screen and button layout, sounds, battery drain, prop, flags |
| `frame.png` | The radio image shown on screen |
| `inventory.png` | Inventory image (used through the item metadata on ox_inventory) |
| `audio/*.mp3` | `transmit_on`, `transmit_off`, `channel_busy`, `emergency` |

Useful `data.json` fields:

| Field | Meaning |
|-------|---------|
| `name` | Model name shown on the info screen |
| `propModel` | Prop in the player's hand |
| `waterResist` | `true`: immune to water damage |
| `moveable` | `true`: the DRAG menu item lets players move the radio on screen |
| `battery.drain.idle` / `battery.drain.transmitting` | Drain in percent per second while on / while transmitting |
| `audio.<sound>.volume` | Volume of each model sound (0 to 1) |

## Giving radios

- `/giveradio <id> <type> [programmed]` (admin): gives a radio of that type. `programmed` defaults to `true`; `false` gives an unprogrammed radio that plays the programming sequence on first power on.
- `/radiotypes` (admin): lists the radio types.
- Any other way to add the item works too (shops, job armory, `AddItem`), as long as the metadata carries the radio type:

```lua
-- ready to use
exports.ox_inventory:AddItem(source, 'epsilon_radio', 1, { type = 'lspd', programmed = true })

-- plays the programming sequence on first power on, then works
exports.ox_inventory:AddItem(source, 'epsilon_radio', 1, { type = 'lspd' })
```

A radio without `type` shows NO RADIO TYPE and cannot be used. The serial number, label, image and defaults are filled in when the item is created (ox_inventory) or first used (qb, lj, tgiann).