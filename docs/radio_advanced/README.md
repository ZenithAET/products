# Overview

Radio: Advanced is a public safety radio system for roleplay servers. It runs its own audio engine: the player's microphone is captured and Opus encoded in the game UI, relayed by your game server and played back through a radio effect chain. Radio audio travels over your game server's own network events, so it needs no extra voice server, no open ports and no domain. It does not use Mumble radio channels, and your proximity voice (pma-voice or similar) keeps working as it is.

## Why it is the best

Most FiveM radios are a Mumble channel with a filter on top. Radio: Advanced is a radio.

- **It sounds like the real thing.** P25-style digital voice from our own MBE vocoder, not an EQ preset. A fixed radio delay, transmit clicks, busy tone and roger beep. Dispatch sounds like dispatch.
- **The world is in the radio.** Your siren screams under your voice in a pursuit, gunshots cut through a shots fired call, the rotor drones under the air unit. Your partner shouting next to you gets picked up, quieter from the back seat.
- **The radio is in the world.** Radios play out loud: from a hip, from an empty patrol car with its door open, muffled behind closed windows. Wear an earpiece and nobody hears your traffic. Your radio can give you away.
- **One talker per channel.** Key up on a busy channel and the radio still comes to your mouth, but you get the talk prohibit tone until you let go, like a real system. No more three people talking over each other.
- **Know who is talking.** The talker ID (callsign, unit name or character name) shows on the screen and in the overlay while they talk.
- **Private calls.** Call one unit from the menu and talk to them alone while both radios stay on their channels. Your CAD or dispatch can start one with an export.
- **Nothing to host.** No voice server, no ports, no domain, no extra library. Drop it in, add the item, ensure it.
- **Secure by design.** The server checks the real item, the job and the channel on every transmission and validates every audio packet. Clients cannot invent frequencies or talk on channels they do not own.
- **A device, not a menu.** Seven handheld models and a vehicle head unit with their own screens, buttons, boot and programming sequences, zones, scan with priority, battery life and charging.
- **Open where it matters.** Configs and framework and inventory bridges are open source. Qbox, QBCore, ESX, standalone or your own framework; ox_inventory, qb, lj, tgiann or no inventory at all.

## What you will not find here

Some radios on the market come with homework. This one does not.

- **No accounts.** Some radios want you to sign up on their website, then sign up every player too. Ours wants a microphone.
- **No seat limits.** Some radios count how many players may use them at the same time and sell you the next tier. Your whole police department can be on the air at once, and so can the fire department.
- **No paid upgrades.** Take a subscription or a lifetime license, your choice. Either way every update is included; you never buy the radio again to get a new version.
- **No port forwarding.** Some radios ask you to open ports on your server and hope your host allows it. Ours rides on the connection your players already have.
- **No external server.** Some radios want a second machine, a VPS or a voice bridge running next to your game server, plus a domain and a certificate to go with it. Ours runs inside your game server. If your server is up, the radio is up.
- **No third party in the middle.** Your players' voices go from your server to your players and nowhere else.
- **No "it is just Mumble".** A Mumble channel with a crackle filter is a group call. A radio has a delay, a busy tone, one talker at a time, a battery, a speaker that other people can hear, and a sound that changes when the channel goes digital.

## Requirements

- OneSync
- [ox_lib](https://github.com/overextended/ox_lib/releases)
- Framework (auto detected): qbx_core, qb-core, es_extended, standalone, or your own (`custom`)
- Inventory (auto detected): ox_inventory, qb-inventory, lj-inventory, tgiann-inventory, standalone (no item), or your own (`custom`)

## How it works

- **Item based:** a radio is an inventory item (`epsilon_radio` by default). Its channel, zone, volume, scan list, battery and power state live in the item metadata, so they follow the radio when it is dropped, stashed or handed over.
- **Server authority:** the server checks the real item, the player's job and the channel before a player may join or transmit. When the radio leaves the inventory the session ends.
- **Radio types:** each department gets a radio type in `config/radios.lua` with its own zones, channels, job lock and handheld model.
- **Voice path:** push to talk captures the microphone in the UI, encodes it with Opus (about 4 KB/s per listener) and sends it to the server as normal net events. The server validates every packet, rate limits it per player and relays it to everyone on the channel.
- **Realistic timing:** a fixed radio delay, transmit on and off clicks, a channel busy tone and a roger beep. One talker per channel at a time.

## Features

- **P25-style digital voice:** channels or whole radio types marked `digital = true` run through an MBE vocoder, so they sound clean but synthetic, like a real P25 radio. Three profiles: `clean`, `mobile` and `weak` (lost frame warble).
- **3D speaker bleed:** radios play out loud. Players next to you hear your channel from your hip or from your patrol car, muffled when the doors are closed. Headset users do not leak.
- **Mic pickup:** people talking right next to a transmitting player are picked up by that radio, at seat based levels inside vehicles.
- **Transmit environment:** sirens (ALS, LVC, BozLights, epsilon_emergsiren, native), gunshots and helicopter rotor noise are mixed into your transmission.
- **Vehicle radio:** a mobile head unit per vehicle with its own channel plan, shared by the front seats and usable from an open door.
- **7 handheld models:** each with its own screen layout, sounds, battery life and prop.
- **Scan and priority scan:** up to 16 channels; the receiver locks onto the first carrier.
- **Panic button:** emergency tone to the channel, cooldown, an optional framework hook and optional pull to channel.
- **Battery and charging:** drain while powered and while transmitting, charging in configured vehicles, low battery warnings. Optional water damage.
- **Headset and earpiece:** detected from clothing, left, right or both ears.
- **Animations and props:** clothing based animation presets, a player menu (`/radioanim`), vehicle seat animations. Props work with `sv_entityLockdown strict`.
- **Channel list:** live list of who is on the channel, with optional custom unit names.
- **Movable, scalable UI:** drag the radio anywhere and scale it with `/rscale`.