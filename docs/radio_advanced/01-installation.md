# Installation

## 1. Resource

1. Download `epsilon_radio_advanced` from your [Cfx.re portal](https://portal.cfx.re/assets/granted-assets) and put the folder in your resources. Do not rename the folder: the resource name is part of the item image paths and the exports.
2. Start it after ox_lib, your framework and your inventory:

```cfg
ensure ox_lib
ensure qbx_core          # or qb-core / es_extended
ensure ox_inventory      # or your inventory
ensure epsilon_radio_advanced
```

OneSync must be on. No convars, ports or voice server are needed.

Framework and inventory are detected automatically (`Framework = 'auto'`, `Inventory = 'auto'` in `config/general.lua`). Set them by hand only if detection picks the wrong one.

## 2. Item

The radio is one item, `epsilon_radio` (change it with `Item` in `config/general.lua`). The radio type (department, model, channel plan) is stored in the item metadata, so you only need one item for every department.

### ox_inventory

Add to `ox_inventory/data/items.lua`:

```lua
['epsilon_radio'] = {
    label = 'Radio',
    weight = 500,
    stack = false,
    close = true,
    client = {
        export = 'epsilon_radio_advanced.useRadio',
    },
},
```

The label and the inventory image are set per radio type through the metadata, so every department shows its own model. No image file needs to be copied.

### qb-inventory / lj-inventory

Add to `qb-core/shared/items.lua`:

```lua
epsilon_radio = {
    name = 'epsilon_radio',
    label = 'Radio',
    weight = 500,
    type = 'item',
    image = 'epsilon_radio.png',
    unique = true,
    useable = true,
    shouldClose = true,
    description = 'Handheld radio',
},
```

The useable item is registered by the resource. For the image, copy `models/_PORTABLE/<model>/inventory.png` of the model you want into your inventory's image folder as `epsilon_radio.png`.

### tgiann-inventory

Add the item to tgiann's item list the same way (unique, useable). The resource registers the use callback through qb-core or ESX, whichever is running.

### No inventory (standalone)

With `Inventory = 'standalone'` there is no item. Players pick a radio type with `/setradio <type>` (without a type it lists them) and open it with the `OpenRadio` key (default `O`). The radio is kept until the player leaves the server. On a framework with jobs, `/setradio` still checks the job of the radio type.

ESX's default inventory is not supported. On ESX use ox_inventory, tgiann-inventory, a custom bridge or standalone.

## 3. Admin permission

`/giveradio` and `/radiotypes` are admin commands:

| Framework | Who is admin |
|-----------|--------------|
| Qbox | `admin` permission, or the `epsilon_radio.admin` ACE |
| QBCore | `admin` permission, or the `epsilon_radio.admin` ACE |
| ESX | groups `admin`, `superadmin`, `owner` or ESX `AdminGroups`, or the `epsilon_radio.admin` ACE |
| standalone / custom | the `epsilon_radio.admin` ACE |

Grant the ACE in `server.cfg`:

```cfg
add_ace group.admin epsilon_radio.admin allow
```

The server console can always run the commands.

## 4. First test

1. Join and run `/radiotypes` to see the configured radio types (`lspd`, `lssd` by default).
2. Give yourself a radio: `/giveradio <your id> lspd`. Add `false` at the end to get an unprogrammed radio that plays the programming sequence first.
3. Use the item. Turn the power knob, pick a channel and hold `Caps Lock` to talk.
4. A second player on the same channel hears you. The player's job must match the radio type's `job` (`police` for `lspd`).

The radio opens the player's default microphone (the Windows default recording device). If it cannot be opened, the transmission stops at once.

## Updating

- Replace the whole folder, but keep your `config/` files and compare them with the new defaults in the changelog.
- On start the server console lists newer releases and their changes when an update is available.