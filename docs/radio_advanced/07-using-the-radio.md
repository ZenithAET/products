# Using the radio

This page is for players. Keys are the defaults; every key can be changed in Settings, Key Bindings, FiveM.

## Basics

1. Use the radio item to open it (standalone: `/setradio <type>` once, then `O`).
2. Turn the **power knob**. A new radio plays its programming sequence first, then boots.
3. Pick a zone and a channel.
4. Hold `Caps Lock` to talk. The red TX light shows you are transmitting. Wait for the channel to be free: if someone else is talking, or the radio is not allowed to transmit, the radio still comes up but repeats the busy tone until you let go.

Press `E` to focus the radio and click its buttons with the mouse; press `E` again to give control back to the game. `Esc` or using the item again closes the radio. A closed radio stays on and keeps receiving.

## Keys

![Default keys](radio-keys.webp)

| Key | Action |
|-----|--------|
| `Caps Lock` | Talk on the handheld |
| `Left Alt` | Talk on the vehicle radio |
| `Page Up` / `Page Down` | Channel up / down |
| `E` | Focus the radio (mouse control) |
| `I` | Show or hide the vehicle radio |
| `F6` | Emergency (panic) |
| `O` | Open the radio (standalone mode only) |

## Buttons

![Radio controls: power knob, channel knob, soft keys, HOME and navigation pad](radio-controls.webp)

| Button | Action |
|--------|--------|
| Power knob | On with the boot sequence, off |
| Channel knob | Channel up and down (locked while you talk) |
| VOLM | Volume overlay; adjust and mute |
| ZONE | Pick a zone |
| HOME | Open the menu |
| Emergency button | Panic, same as `F6` |

## Menu (HOME)

![The HOME menu](radio-home-menu.webp)

| Item | What it does |
|------|--------------|
| INFO | Model, serial number, radio details |
| BATTERY | Charge level and charging state |
| OVERLAY | Small on-screen box with the current channel and TX / RX state, shown while the radio is closed. On/off, corner and offset. |
| CHANNEL LIST | On-screen list of who is on your channel and who is talking, shown while the radio is closed or not focused. On/off, corner and offset. |
| SCAN | Scan on/off and the scan list (below) |
| NAME | Set the unit name others see on the channel list (if the server allows custom names) |
| DRAG | Move the radio on screen: drag it, `Enter` saves, `Backspace` cancels |
| MIC CLICKS | Your own transmit clicks on or off |

The vehicle radio menu has INFO, SCAN and DRAG.

Overlay, channel list, position, size and mic click settings are saved on your PC. `/rscale <size>` changes the radio size (for example `/rscale 0.9`).

## On the air

![Channel list with the talking unit highlighted, RX on the radio](radio-on-air.webp)

While someone talks, the RX light is on and their name is highlighted on the channel list. While you talk, TX is on.

The talker ID (callsign, the name set in the menu, or the character name) shows under the channel name and in the channel overlay while they talk, and stays a few seconds after. A scanned channel shows it too.

## Individual call

A private call to one unit. Open HOME, pick CALL, then the unit. Both radios beep, the top line reads PRIVATE CALL and the other unit's ID shows under the channel. While the call is up, PTT on the handheld talks to that unit only; the channel does not hear it and a busy channel does not block it. The call ends from HOME > END CALL, on either side, or after 20 seconds without talk. Both radios stay on their channels the whole time.

## Scan

With scan on, the radio also listens to the channels in its scan list. When one of them carries a transmission, the receiver locks onto it until it goes quiet; your selected channel always works as before. Talking always goes out on the selected channel.

In the scan list each channel is a member, priority 1 or priority 2. A new radio scans every channel of its plan, with the zone's priority channel as priority 1. Up to 16 channels (server setting). The handheld and the vehicle radio have separate scan lists.

## Vehicle radio

- Patrol cars and other configured vehicles have a head unit. `I` shows it, `Left Alt` talks on it.
- Driver and front passenger can talk; the other seats listen.
- From outside, open a front door and stand next to it to use it.
- An empty car with the radio on plays the channel out loud through open doors.

## Battery

- The battery drains while the radio is on, faster while talking. Warnings at 25 %, 15 % and 5 %. At 0 % the radio turns off.
- Sitting in a front seat of a police car or ambulance with the engine running charges it (server settings).
- Water breaks most radios when they are on. A broken radio cannot be used anymore.

## Headset

With an earpiece or headset on (detected from your clothing), the radio plays only in your ear and people around you do not hear it. Without one, everyone near you hears your radio.

## Animation

`/radioanim` picks your talk animation: automatic from clothing, random, or one fixed animation.

## Commands

| Command | Who | What |
|---------|-----|------|
| `/radioanim` | everyone | Pick your talk animation |
| `/rscale <size>` | everyone | Radio size |
| `/radio_voice_reset` | everyone | Reset your radio voice if your transmissions sound broken to others |
| `/setradio <type>` | standalone mode | Choose a radio type |
| `/giveradio <id> <type> [programmed]` | admin | Give a radio |
| `/radiotypes` | admin | List the radio types |

Server owners can rename or turn off these commands in `config/general.lua` (`Commands`).