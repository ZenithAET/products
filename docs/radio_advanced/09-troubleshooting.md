# Troubleshooting

## Nobody hears me

- Check that you and the listener are on the same frequency (the channel list shows who is on the channel).
- Your job must match the radio type's `job`. A radio of another department does not open.
- The radio must be on and have battery. A broken (water damaged) radio does not work.
- Windows default recording device: the radio uses the default microphone, not the one chosen in FiveM's voice settings. Set the right microphone as default in Windows sound settings.
- If transmissions sound broken to others, run `/radio_voice_reset`.

## I hear nothing

- Check the radio volume (VOLM) and that it is not muted.
- Someone on your channel may be talking: only one talker at a time is played.
- With scan on, the receiver can be locked on another scanned channel for a moment.

## Radios are too loud around players

That is speaker bleed. Lower `Voice.Bleed.Volume` in `config/general.lua` (`0.25` is a good start), shorten `HandheldRange` / `VehicleRange`, or give officers earpieces (see [Headset and animations](06-headset-and-animations.md)).

## Bystander voices are too loud in transmissions

Lower `Voice.MicPickup.Volume` or `Range`, or set `Voice.MicPickup.Enabled = false`.

## Sirens are not heard in transmissions

- Set `SirenProvider` in `config/environment.lua` to your siren script, or `'auto'`.
- Add your vehicle models to `VehicleSirenGroups`.
- For an unsupported siren script, call the `setEnvSirenTone` export when the tone changes.

## Items

- **Item does nothing on use (ox_inventory):** the item needs `client = { export = 'epsilon_radio_advanced.useRadio' }`, and the resource folder must be named `epsilon_radio_advanced`.
- **NO RADIO TYPE on the screen:** the item has no `type` in its metadata. Give radios with `/giveradio` or add `type` when adding the item.
- **Cannot pick up a second radio:** `MaxRadiosPerPlayer` is 1 by default.

## Admin commands say no permission

Add `add_ace group.admin epsilon_radio.admin allow` to `server.cfg` and make sure you are in `group.admin`. On Qbox and QBCore the framework `admin` permission also works.

## Key conflicts

All keys are FiveM key bindings. Players change them in Settings, Key Bindings, FiveM. `E` (focus) is also GTA's interact key; pick another default in `config/general.lua` if it clashes on your server. Changing a default only affects players who never changed that key.

## Debug log

Set `Debug = true` in `config/general.lua`, restart the resource and reproduce the problem. Send the F8 output and the server console lines that start with `[epsilon_radio_advanced]` to our [Discord](https://discord.gg/RSAxC6KvPK). Turn it off again afterwards.