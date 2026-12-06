# Voice and audio

## Voice path

1. Push to talk opens the player's default microphone in the game UI. The audio is band limited, run through the radio effect chain of the device and Opus encoded.
2. Packets go to your game server as normal net events. The server checks the item, job, channel and transmit session of every packet and rate limits each player.
3. Everyone on the channel (and anyone scanning it) receives the packet and plays it after a fixed radio delay of 350 ms, with transmit clicks, busy tone and roger beep.

There is no external voice server. Proximity voice (pma-voice, Mumble) is not touched. Radio voice uses about 3 to 4 KB/s per listener at the default quality.

One talker per channel: a second player keying up on a busy channel gets the busy tone, repeated every second while the key stays down (talk prohibit), with the radio at the mouth. A player cannot change channel while transmitting. An individual call is not channel traffic: it neither makes the channel busy nor waits for it.

## Digital voice (P25 style)

Mark a radio type or a single channel `digital = true` in `config/radios.lua` (or `config/vehicles.lua` for own vehicle zones). The talker's voice runs through an MBE vocoder before it is encoded, so it sounds clean but synthetic, like a P25 radio. Analog channels keep the classic band limited radio sound.

`Voice.Digital` in `config/general.lua`:

| Key | Default | Meaning |
|-----|---------|---------|
| `Enabled` | `true` | `false` turns every channel analog. |
| `Profile` | `'clean'` | `'clean'`: clear handheld. `'mobile'`: slightly fuller, like a mobile unit. `'weak'`: weak signal, lost frames warble. |

## Speaker bleed

A radio that receives a transmission plays it out loud. Players near the radio hear it in 3D from the player's position or from the vehicle, muffled when the vehicle's doors and windows are closed. Players wearing a headset or earpiece do not leak (see [Headset and animations](06-headset-and-animations.md)). Channel members who already hear the channel on their own radio do not get a second copy. Only players in the same routing bucket hear a radio.

`Voice.Bleed` in `config/general.lua`:

| Key | Default | Meaning |
|-----|---------|---------|
| `Enabled` | `true` | Speaker bleed on or off. |
| `HandheldRange` | `8.0` | Range of a handheld in meters. |
| `VehicleRange` | `10.0` | Range of a vehicle radio with an open door or window. A closed vehicle carries about 5 m, muffled. |
| `Volume` | `0.5` | Bleed loudness relative to the radio's own volume. Lower it if radios sound too loud around players (`0.25` is a good start). |

Transmit clicks, roger beeps and the emergency tone bleed the same way.

## Mic pickup

Voices right next to a transmitting player get into their transmission, like a real radio microphone. The bystander's game voice is detected (they must be talking in proximity chat) and their microphone is mixed in quietly under the talker. Inside a vehicle the level follows the seat: the front seat beside the talker is quiet, the back seats much quieter, and a closed vehicle barely lets outside voices in.

`Voice.MicPickup` in `config/general.lua`:

| Key | Default | Meaning |
|-----|---------|---------|
| `Enabled` | `true` | Mic pickup on or off. |
| `Range` | `3.0` | Distance in meters at which bystanders are picked up. |
| `Volume` | `1.0` | Level of the picked up voices (0.5 = half). |

## Transmit environment

`config/environment.lua` mixes the world around the talker into the transmission while push to talk is held: sirens, gunshots and helicopter rotors.

| Key | Default | Meaning |
|-----|---------|---------|
| `Enabled` | `true` | Environment sounds in transmissions on or off. |
| `MaxSimultaneousCues` | `2` | Gunshot cues that can play at once. |
| `Playback` | | Gunshot distance: `NearRange` / `FarRange` (meters), gain and low pass for near and far. Shots further than `FarRange` are not heard. |
| `SirenPlayback` | | Siren level and low pass in the cabin (`Cabin`), near and far (`FarRange`). |
| `WeaponGroups` | pistols | Weapon groups with a sound file, gain, cooldown and member weapons. |
| `Weapons` | `{}` | Per weapon overrides keyed by weapon hash, with `file` and `gain` (example in the file). |
| `SirenPresets` | `siren1`, ALS packs | Siren sound packs: folder under `web/dist/voice-env/sirens/`, `warningFile`, `rumbler`, `gains`. |
| `DefaultSirenPreset` / `DefaultTone` | `siren1` / `wail` | Used when no group or ALS setup matches. |
| `AlsSirenPresets` | | ALS siren name to preset (read from ALS `EquipmentSetups`). |
| `VehicleSirenGroups` | police models | Which preset each vehicle model uses; `tones` limits which tones get mixed. |
| `SirenProvider` | `'als'` | Siren script that tells which tone is on (below). |
| `NativeTreatLightsAsSiren` | `false` | Native provider only: count emergency lights as siren. |
| `Beds.helicopter_rotor` | rotor loop, gain `0.1` | Rotor noise under transmissions from a helicopter. |

### Siren providers

| `SirenProvider` | Siren script |
|-----------------|--------------|
| `'als'` | Advanced Lighting System |
| `'lvc'` | Luxart Vehicle Control |
| `'bozlights'` | BozLights, lux_vehcontrol |
| `'emergsiren'` | epsilon_emergsiren, Renewed-Sirensync |
| `'native'` | GTA sirens |
| `'auto'` | ALS, then BozLights, then LVC, then emergsiren, else native |

If the configured script is not running, native sirens are used. Use `'auto'` if you are not sure which one your server runs.

Siren sounds are files in `web/dist/voice-env/sirens/<folder>/` (`wail`, `yelp`, `warning` or the `warningFile`, `airhorn`, and a `rumbler/` subfolder for packs with `rumbler = true`). Add your own pack by adding a folder and a preset.

## Sounds

| Sound | Where it comes from |
|-------|---------------------|
| Transmit on / off, busy, emergency | Per model, `models/<kind>/<model>/audio/*.mp3`, played in the UI. Volume in `data.json`. |
| Buttons, channel switch, power, battery beeps | Native GTA sounds (`audio/`), only for the radio user. `NativeSounds = false` turns them off. |