# Configuration

## Config files

| File | Contents |
|------|----------|
| `config/general.lua` | framework, inventory, item, keys, panic, UI scale, battery, water damage, voice |
| `config/radios.lua` | radio types: job, handheld model, zones and channels ([Radios and channels](03-radios-and-channels.md)) |
| `config/vehicles.lua` | vehicle radio types, seats, outside access ([Vehicle radio](04-vehicle-radio.md)) |
| `config/environment.lua` | sirens, gunshots and rotor noise in transmissions ([Voice and audio](05-voice-and-audio.md)) |
| `config/headset.lua` | headset and earpiece detection from clothing ([Headset and animations](06-headset-and-animations.md)) |
| `config/animations.lua` | hold and talk animations, props, `/radioanim` ([Headset and animations](06-headset-and-animations.md)) |

The config files and `_bridge/` are not escrowed. Restart the resource after a change; config is read once on start.

## General

| Key | Default | Meaning |
|-----|---------|---------|
| `Debug` | `false` | Prints debug lines in F8 and the server console and enables the voice test commands. Keep it off on a live server. |
| `Framework` | `'auto'` | `'auto'`, `'qbx'`, `'qb'`, `'esx'`, `'standalone'` or `'custom'`. Auto picks the first started of qbx_core, qb-core, es_extended, otherwise standalone. |
| `Inventory` | `'auto'` | `'auto'`, `'ox_inventory'`, `'qb'`, `'lj'`, `'tgiann'`, `'standalone'` or `'custom'`. Auto picks the first started of ox_inventory, tgiann-inventory, qb-inventory, lj-inventory, otherwise standalone (no item). |
| `Item` | `'epsilon_radio'` | Item name of the radio. |
| `ProgrammingDurationMs` | `7500` | Length of the programming sequence an unprogrammed radio plays on first power on. |
| `MaxRadiosPerPlayer` | `1` | How many radios one player can carry. Enforced when items are moved, given or added. |
| `UseRealTimeClock` | `false` | `true`: the radio clock shows the server's real time. `false`: in-game time. |
| `NativeSounds` | `true` | Native GTA sounds for buttons, channel switch, power and battery beeps. Only the radio user hears them. `false` turns them off. |
| `PowerKnobCooldownMs` | `500` | Minimum time between two power knob turns. |

## Commands

Chat commands. A string renames a command, `false` turns it off.

```lua
Commands = {
    GiveRadio = 'giveradio',          -- admin: give a radio
    RadioTypes = 'radiotypes',        -- admin: list radio types
    SetRadio = 'setradio',            -- standalone inventory only
    UiScale = 'rscale',               -- player: radio size
    VoiceReset = 'radio_voice_reset', -- player: rebuild a broken voice session
},
```

| Key | Default | Command |
|-----|---------|---------|
| `GiveRadio` | `'giveradio'` | `/giveradio <id> <type> [programmed]`, admin |
| `RadioTypes` | `'radiotypes'` | `/radiotypes`, admin |
| `SetRadio` | `'setradio'` | `/setradio [type]`, standalone inventory only |
| `UiScale` | `'rscale'` | `/rscale [size]`, also needs `UiScale.Enabled` |
| `VoiceReset` | `'radio_voice_reset'` | `/radio_voice_reset` |

The animation menu command is `Command` in `config/animations.lua` (`false` turns it off). The voice test commands `/radio_voice_loopback` and `/radio_voice_echo` only exist while `Debug = true`.

## Keybinds

![Default keybinds and their config names](config-keybinds.webp)

Default keys. They are FiveM key bindings, so every player can change them in Settings, Key Bindings, FiveM.

| Key | Default | Action |
|-----|---------|--------|
| `Focus` | `E` | Toggle mouse focus on the open radio (click buttons, drag) |
| `OpenRadio` | `O` | Open the radio. Standalone mode only; with an inventory the item is used instead. |
| `OpenVehicleRadio` | `I` | Show or hide the vehicle radio |
| `PushToTalk` | `CAPITAL` (Caps Lock) | Talk on the handheld |
| `VehiclePushToTalk` | `LMENU` (Left Alt) | Talk on the vehicle radio |
| `Panic` | `F6` | Emergency button |
| `ChannelUp` / `ChannelDown` | `PAGEUP` / `PAGEDOWN` | Change channel (150 ms cooldown, locked while transmitting) |

If a player binds both push to talk keys to the same key, the handheld wins while it is powered; when it cannot transmit the press goes to the vehicle radio.

## Panic

| Key | Default | Meaning |
|-----|---------|---------|
| `Enabled` | `true` | Panic button on or off. |
| `CooldownMs` | `30000` | Time before the same player can press panic again. |
| `Announce` | `true` | Calls `Bridge.panicPressed(source, coords)` in your framework bridge. It is empty by default: hook your dispatch or MDT there. |
| `PullAllToChannel` | `false` | `true` moves every player whose radio has the panic channel in its plan onto that channel. |

Panic plays the emergency tone to everyone on the presser's channel (handheld first, else the vehicle radio).

## UI scale

`/rscale <value>` sets the player's radio size, saved on their PC. Without a value it shows the current size.

| Key | Default | Meaning |
|-----|---------|---------|
| `Enabled` | `true` | Allow `/rscale`. |
| `Min` / `Max` | `0.75` / `1.25` | Allowed range. |
| `Default` | `1.0` | Size for players who never set one. |
| `Step` | `0.05` | Not used yet. |

## Battery

The battery drains while the radio is on and faster while transmitting. How fast is set per handheld model in `models/_PORTABLE/<model>/data.json` (`battery.drain`, percent per second), so a model can have a longer battery life than another. At 0 % the radio turns off and cannot transmit.

| Key | Default | Meaning |
|-----|---------|---------|
| `Enabled` | `true` | Battery on or off. Off: radios never drain. |
| `TickIntervalMs` | `5000` | How often drain and charge are applied. |
| `DrainPercentPerTick` | `0.05` | Drain for radios without a model drain value (fallback only). |
| `FlushIntervalMs` | `60000` | How often the level is written to the item. The server rejects implausible jumps. |
| `ChargeInVehicles` | `true` | Charge the handheld while sitting in an allowed vehicle. |
| `RequireEngine` | `true` | Only charge with the engine running. |
| `AllowEmergencyClass` | `true` | Every emergency class vehicle (class 18) can charge, besides the whitelist. |
| `FullChargeDurationSeconds` | `900` | Time from 0 to 100 %. |
| `AllowedSeats` | `{ -1, 0 }` | Seats that charge (-1 driver, 0 front passenger). |
| `WhitelistedVehicles` | police, ambulance | Vehicle models that charge. |
| `BlacklistedVehicles` | `{}` | Models that never charge, even emergency class. |
| `Warnings` | `{ 25, 15, 5 }` | Low battery warnings at these percentages. |

## Water damage

| Key | Default | Meaning |
|-----|---------|---------|
| `Enabled` | `true` | A powered radio breaks when the player swims or stands in water. Models with `waterResist: true` in their `data.json` are immune. |
| `CheckIntervalMs` | `1000` | How often the check runs. |

A broken radio stays broken in its metadata. Give a new one or clear `broken` in the item metadata.

## Voice

| Key | Default | Meaning |
|-----|---------|---------|
| `Enabled` | `true` | Radio voice on or off (UI only when off). |
| `Volume` | `60` | Default radio volume (0 to 100) for new radios. |
| `Quality` | `24000` | Opus bitrate in bits per second. 16000 to 24000 is clear radio voice at about 3 to 4 KB/s per listener. |
| `MicClicks.Enabled` | `true` | Transmit on and off clicks, busy tone, emergency tone. Players can also turn clicks off for themselves in the radio menu. |
| `MicClicks.TransmitOn` / `TransmitOff` / `ChannelBusy` / `Emergency` | `true` | Each sound on its own. |
| `PTT.BlockWhenDead` | `true` | Dead players cannot transmit. |
| `PTT.BlockWhenShooting` | `false` | Players cannot transmit while shooting. |
| `PTT.MaxTransmitSeconds` | `30` | A held key is released after this long. |
| `ChannelList.Enabled` | `true` | Live member list of the channel. |
| `ChannelList.AllowCustomNames` | `true` | Players can set their own unit name in the menu (NAME). |
| `ChannelList.MaxNameLength` | `24` | Name length limit. |
| `TalkerId.Enabled` | `true` | Listeners see who is transmitting under the channel name and in the channel overlay. |
| `TalkerId.Source` | `{ 'callsign', 'channelname', 'name', 'serverid' }` | Tried in order, the first with a value is shown: framework callsign, the name set in the radio menu, character name, server id. |
| `TalkerId.HoldSeconds` | `4` | How long the ID stays after the talker lets go. |
| `TalkerId.MaxLength` | `16` | ID length limit. |
| `IndividualCall.Enabled` | `true` | Private calls between two handhelds (HOME > CALL). |
| `IndividualCall.TimeoutSeconds` | `20` | The call ends after this long without talk. |
| `IndividualCall.MaxUnits` | `50` | Longest unit list in the CALL menu. |
| `Scan.MaxChannels` | `16` | Channels a radio can scan at once. |
| `Bleed.*` | | Radios heard out loud by players nearby, see [Voice and audio](05-voice-and-audio.md). |
| `MicPickup.*` | | Voices next to a transmitting player, see [Voice and audio](05-voice-and-audio.md). |
| `Digital.Enabled` | `true` | P25-style digital voice for radios and channels with `digital = true`. |
| `Digital.Profile` | `'clean'` | `'clean'`, `'mobile'` or `'weak'` (lost frame warble). |