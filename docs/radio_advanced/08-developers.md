# Developers

Everything another resource can call, read or replace. Every example can be copied as it is; replace the resource name only if you renamed the folder (do not).

`deviceKind` is `'handheld'` or `'vehicle'` wherever it appears, and defaults to `'handheld'`.

## Client exports

### useRadio

Opens the radio for an inventory item, or closes it when that radio is already open. Same as using the item.

| Parameter | Type | |
|-----------|------|--|
| `item` | table | `{ name, slot, metadata }`, the item as your inventory returns it |

```lua
local item = exports.ox_inventory:Search('slots', 'epsilon_radio')[1]
if item then
    exports.epsilon_radio_advanced:useRadio(item)
end
```

### closeRadio

Closes the radio UI. The radio stays on and keeps receiving.

```lua
-- Put the radio away when your own UI opens
exports.epsilon_radio_advanced:closeRadio()
```

### endRadioSession

Ends the whole session: UI, voice and animation. Use it when your script takes the radio away.

```lua
exports.epsilon_radio_advanced:endRadioSession()
```

### isOpen, isFocused, isPowered

Returns `true` when the radio UI is open, when it has mouse focus, and when the handheld is on.

```lua
local radio = exports.epsilon_radio_advanced

if radio:isOpen() and radio:isFocused() then
    -- the player is clicking on the radio, skip your own key handling
end

if not radio:isPowered() then
    lib.notify({ description = 'Turn your radio on first', type = 'error' })
end
```

### getActiveSlot, getActiveSerial, getActiveRadioItem

The slot, serial number and inventory item of the radio that is open.

```lua
local slot = exports.epsilon_radio_advanced:getActiveSlot()
local serial = exports.epsilon_radio_advanced:getActiveSerial()
local item = exports.epsilon_radio_advanced:getActiveRadioItem()

print(('radio %s in slot %s, type %s'):format(serial, slot, item and item.metadata.type))
```

### getRadioData

The current state of the open radio: type, zone, channel, volume, battery and more.

```lua
local data = exports.epsilon_radio_advanced:getRadioData()
if data then
    local channel = data.channels[data.channelIndex + 1]
    print(('%s on %s (%.4f), battery %d%%'):format(data.label, channel.name, channel.frequency, data.battery.level))
end
```

### toggleFocus, setFocus

Gives the radio mouse focus, or takes it away.

| Parameter | Type | |
|-----------|------|--|
| `focused` | boolean | `true` to focus, `false` to release |

```lua
exports.epsilon_radio_advanced:setFocus(true)
exports.epsilon_radio_advanced:toggleFocus()
```

### SetRadioFocusAllowed, IsRadioFocusAllowed

Blocks the focus key while another UI needs the keyboard, then allows it again.

```lua
-- your phone opens
exports.epsilon_radio_advanced:SetRadioFocusAllowed(false)

-- your phone closes
exports.epsilon_radio_advanced:SetRadioFocusAllowed(true)

print(exports.epsilon_radio_advanced:IsRadioFocusAllowed())
```

### startRadioPtt, stopRadioPtt

Starts and stops a transmission, as if the player held the push to talk key.

| Returns | |
|---------|--|
| `started` | `true` when the transmission started |
| `reason` | when not started: `'unavailable'` (radio off, no channel, dead), `'busy'` (someone is talking), `'transmitting'` (the other device is talking), `'active'` (already talking) |

```lua
-- talk for 3 seconds on the handheld
local started, reason = exports.epsilon_radio_advanced:startRadioPtt('handheld')
if started then
    SetTimeout(3000, function()
        exports.epsilon_radio_advanced:stopRadioPtt('handheld')
    end)
else
    print('cannot transmit: ' .. reason)
end
```

### isRadioTransmitting

`true` while the player transmits on that device.

```lua
CreateThread(function()
    while true do
        if exports.epsilon_radio_advanced:isRadioTransmitting('handheld') then
            -- show your own talking icon
        end
        Wait(250)
    end
end)
```

### connectRadioVoice, disconnectRadioVoice

Connects voice to a frequency without the radio UI, or disconnects it. The server still checks the item, the job and the channel, so this cannot open channels the player has no radio for.

| Parameter | Type | |
|-----------|------|--|
| `frequency` | number | Channel frequency from `config/radios.lua` |
| `volume` | number | 0 to 100 |
| `radioType` | string | Radio type id, for example `'lspd'` |
| `deviceKind` | string | `'handheld'` or `'vehicle'` |

```lua
exports.epsilon_radio_advanced:connectRadioVoice(506.7375, 70, 'lspd', 'handheld')
exports.epsilon_radio_advanced:disconnectRadioVoice('handheld')
```

### setRadioVoiceVolume

Sets the radio volume of a device, 0 to 100.

```lua
exports.epsilon_radio_advanced:setRadioVoiceVolume(40, 'handheld')
```

### setRadioHeadset, clearRadioHeadsetOverride, hasRadioHeadset

Forces the headset on or off, goes back to clothing detection, or asks whether the player wears one. With a headset the radio plays only for the player and does not bleed to people nearby.

```lua
-- your EUP menu gave the player an earpiece
exports.epsilon_radio_advanced:setRadioHeadset(true)

-- back to detection from clothing
exports.epsilon_radio_advanced:clearRadioHeadsetOverride()

if exports.epsilon_radio_advanced:hasRadioHeadset() then
    print('radio is private')
end
```

### isRadioHeadsetFromAppearance

`true` when the clothing matches a headset rule in `config/headset.lua`, ignoring any forced value.

```lua
print(exports.epsilon_radio_advanced:isRadioHeadsetFromAppearance())
```

### setEnvSirenTone

Tells the radio which siren tone a vehicle plays, for siren scripts the radio does not support. The tone is mixed into transmissions from or near that vehicle.

| Parameter | Type | |
|-----------|------|--|
| `vehicleOrNetId` | number | Vehicle entity or network id |
| `toneKey` | string or nil | `'wail'`, `'yelp'`, `'warning'`, `'airhorn'`, `nil` for off |

```lua
-- in your siren script, when the tone changes
local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
exports.epsilon_radio_advanced:setEnvSirenTone(vehicle, 'wail')

-- siren off
exports.epsilon_radio_advanced:setEnvSirenTone(vehicle, nil)
```

### getEnvSirenPreset

The siren preset a vehicle uses (current vehicle when omitted).

```lua
print(exports.epsilon_radio_advanced:getEnvSirenPreset())
```

## Server exports

### getPlayersInRadioChannel

Server ids of everyone connected to a frequency.

```lua
local players = exports.epsilon_radio_advanced:getPlayersInRadioChannel(506.7375)
for _, playerId in ipairs(players) do
    TriggerClientEvent('ox_lib:notify', playerId, { description = 'Shift briefing in 5 minutes' })
end
```

### getChannelMembersDetailed

Everyone on a frequency with their name, unit name, talking state and radio, sorted by server id.

```lua
local members = exports.epsilon_radio_advanced:getChannelMembersDetailed(506.7375)
for _, member in ipairs(members) do
    print(member.source, member.displayName, member.talking, member.radio.type)
end
```

Each member:

```lua
{
    source = 12,
    name = 'PlayerName',          -- FiveM name
    displayName = '1-ADAM-12',    -- channel list name
    talking = false,
    radio = { serial = 'EPS-581204417', slot = 4, modelId = 'blackmodel2', type = 'lspd', volume = 70 },
}
```

### movePlayerToRadioChannel

Moves a player's handheld to a frequency of their own radio's channel plan. Returns `false` when their plan has no such channel.

```lua
-- send a unit to TAC-1
local moved = exports.epsilon_radio_advanced:movePlayerToRadioChannel(source, 507.1125)
if not moved then
    print('TAC-1 is not in this radio type')
end
```

### StartIndividualCall, EndIndividualCall, GetIndividualCall

Start a private call between two players' handhelds, for example from a CAD dispatch screen. The caller's radio type is not checked here; the target's type needs `individualCall = true` and both need a handheld on the air. Returns `false` and a reason (`disabled`, `invalid`, `offline`, `no_radio`, `target_no_radio`, `target_not_allowed`, `target_busy`) when it cannot start.

```lua
-- dispatcher (server id 12) calls unit 34
local ok, reason = exports.epsilon_radio_advanced:StartIndividualCall(12, 34)
if not ok then
    print('call failed: ' .. reason)
end

-- who is unit 34 talking to?
local peer = exports.epsilon_radio_advanced:GetIndividualCall(34)

-- hang up (either side)
exports.epsilon_radio_advanced:EndIndividualCall(34)
```

## Events

### Open the radio from your own code

Server side, for example from a custom inventory or a target option:

```lua
TriggerClientEvent('epsilon_radio_advanced:client:use', source, item)
```

### A radio left the player

Ends the session of the radio in that slot. Only needed for custom inventories without swap or remove hooks.

```lua
TriggerClientEvent('epsilon_radio_advanced:client:radioRemoved', source, slot)
```

## State bags

Read them from any resource. Do not write them.

| Bag | Key | Value |
|-----|-----|-------|
| Player | `epsilonRadioChannel` | Frequency of the handheld |
| Player | `epsilonRadioTalking` | `true` while transmitting |
| Player | `epsilonRadioTalkingVehicle` | Net id of the vehicle radio being keyed, `0` otherwise |
| Player | `epsilonRadioTalkingDigital` | `true` while transmitting on a digital channel |
| Player | `epsilonRadioHeadset` | `true` while wearing a headset |

```lua
-- client: show a talking marker over players who transmit
AddStateBagChangeHandler('epsilonRadioTalking', nil, function(bagName, _, value)
    local playerId = GetPlayerFromStateBagName(bagName)
    if playerId == 0 then return end
    print(GetPlayerServerId(playerId), value and 'started' or 'stopped', 'talking')
end)
```

```lua
-- server: who is on which frequency
local frequency = Player(source).state.epsilonRadioChannel
```

## Framework bridge

`_bridge/framework/<name>/server.lua` is open source. For your own framework set `Framework = 'custom'` and fill `_bridge/framework/custom/server.lua`.

### Bridge.isAdmin

Who may use `/giveradio` and `/radiotypes`.

```lua
function Bridge.isAdmin(source)
    return IsPlayerAceAllowed(source, 'epsilon_radio.admin')
end
```

### Bridge.getPlayerJob

The job name that radio types are locked to.

```lua
function Bridge.getPlayerJob(source)
    local player = exports.my_core:GetPlayer(source)
    return player and player.job and player.job.name or nil
end
```

### Bridge.getTalkerInfo

The callsign and character name used for the talker ID and the CALL list (`Voice.TalkerId.Source` picks the order). qbx and qb read `metadata.callsign` and `charinfo`; ESX reads `xPlayer.get('callsign')` and the character name.

```lua
function Bridge.getTalkerInfo(source)
    local player = exports.my_core:GetPlayer(source)
    if not player then return {} end
    return { callsign = player.callsign, name = player.firstname .. ' ' .. player.lastname }
end
```

### Bridge.panicPressed

Called when a player presses panic and `Panic.Announce` is on. Empty by default in every framework file: send it to your dispatch or MDT here.

```lua
function Bridge.panicPressed(source, coords)
    exports.my_dispatch:CreateCall({
        code = '10-99',
        title = 'Officer panic button',
        coords = coords,
        source = source,
    })
end
```

## Inventory bridge

For your own inventory set `Inventory = 'custom'` and fill `_bridge/inventory/custom/server.lua` and `client.lua`. An item is a table `{ name, slot, metadata }`.

Server:

```lua
function Bridge.Inventory.getSlot(source, slot)
    return exports.my_inventory:GetSlot(source, slot)
end

function Bridge.Inventory.setMetadata(source, slot, metadata)
    exports.my_inventory:SetMetadata(source, slot, metadata)
end

function Bridge.Inventory.addItem(source, itemName, count, metadata)
    return exports.my_inventory:AddItem(source, itemName, count, metadata) == true
end

function Bridge.Inventory.countItem(source, itemName)
    return exports.my_inventory:Count(source, itemName) or 0
end

-- First radio of the player: return slot, item
function Bridge.Inventory.getPlayerRadioSlot(source)
    local item = exports.my_inventory:FindFirst(source, Config.Item)
    if item then return item.slot, item end
end

-- { type = 'player', id = source } for player inventories (used by the hooks)
function Bridge.Inventory.getInventory(inventoryId)
    return exports.my_inventory:GetInventory(inventoryId)
end

-- Optional, keep them empty if your inventory has no hooks
function Bridge.Inventory.registerCreateItemHook(filter, callback) end
function Bridge.Inventory.registerSwapHook(filter, callback) end
function Bridge.Inventory.registerRemoveHook(filter, callback) end
function Bridge.Inventory.refreshPlayerRadioMetadata(source) end
```

Client:

```lua
function Bridge.Inventory.getPlayerItemBySlot(slot)
    return exports.my_inventory:GetSlot(slot)
end

function Bridge.Inventory.getPlayerRadioItem()
    return exports.my_inventory:FindFirst(Config.Item)
end
```

Then open the radio when the item is used:

```lua
-- server, in your inventory's use callback
TriggerClientEvent('epsilon_radio_advanced:client:use', source, item)
```

## Item metadata

| Key | Meaning |
|-----|---------|
| `type` | Radio type id from `config/radios.lua` |
| `serial` | Serial number |
| `programmed` | Programming sequence done |
| `power`, `power_knob` | Power state |
| `zoneIndex`, `channelIndex` | Selected zone and channel (0 based) |
| `volume` | 0 to 100 |
| `battery` | `{ level, charging }` |
| `scan` | `{ enabled, members = { ['zone:channel'] = 'member' / 'priority1' / 'priority2' } }` |
| `broken` | Water damaged |
| `label`, `image`, `imageurl` | Set from the radio type and model |

```lua
-- server: hand out a ready LSPD radio on CENTRAL / TAC-1 at 80 % battery
exports.ox_inventory:AddItem(source, 'epsilon_radio', 1, {
    type = 'lspd',
    programmed = true,
    zoneIndex = 0,
    channelIndex = 5,
    battery = { level = 80 },
})
```

## Adding a handheld model

1. Copy a folder in `models/_PORTABLE/`, rename it (the folder name is the model id) and set `id` in `data.json` to the same name.
2. Replace `frame.png` and set `frame.width` and `frame.height`.
3. Set `layout.portable.screen` and every control rectangle in `layout.portable.controls` in percent of the frame (`xPct`, `yPct`, `widthPct`, `heightPct`).
4. Set `propModel` (stream your prop and add it to a `.ytyp`), `battery.drain`, `waterResist`, `moveable` and the sounds in `audio/`.
5. Use the id as `model` of a radio type.

```json
{
  "schemaVersion": 1,
  "kind": "portable",
  "id": "mymodel",
  "name": "My Radio",
  "propModel": "prop_my_radio",
  "waterResist": false,
  "moveable": true,
  "frame": { "file": "frame.png", "width": 732, "height": 2560 },
  "battery": { "drain": { "idle": 0.0019, "transmitting": 0.003 } }
}
```

## Debug

With `Debug = true` in `config/general.lua`:

- F8 and the server console print joins, transmissions and battery events.
- `/radio_voice_loopback [deviceClass]` plays your microphone back through the radio chain locally.
- `/radio_voice_echo` plays your own transmission back after key up, exactly as listeners hear it.