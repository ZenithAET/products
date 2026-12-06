# Headset and animations

## Headset and earpiece

A player wearing a headset or earpiece hears the radio privately: it plays in the chosen ear and does not bleed to players nearby. The headset is detected from clothing in `config/headset.lua`.

| Key | Default | Meaning |
|-----|---------|---------|
| `Enabled` | `true` | Headset detection on or off. |
| `SyncIntervalMs` | `1000` | How often clothing is checked. |
| `Presets` | | Headset types (below). |
| `Peds` | | Clothing rules per ped model (below). |

Presets:

```lua
Presets = {
    left_earpiece = { channel = 'left', volumeScale = 1.0 },
    right_earpiece = { channel = 'right', volumeScale = 1.0 },
    headset = { channel = 'both', volumeScale = 1.0 },
    shoulder = { channel = 'both', volumeScale = 1.0 },
},
```

| Field | Meaning |
|-------|---------|
| `channel` | `'left'`, `'right'` or `'both'`: the ear the radio plays in. |
| `volumeScale` | Volume multiplier for this headset. |
| `animations` | Optional list of talk animations used while this headset is worn (same format as below), for example a shoulder mic pose. |

Rules: the first matching rule of the player's ped model wins. A rule lists clothing component slots (`components`) and prop slots (`props`); any listed slot can match.

```lua
Peds = {
    mp_m_freemode_01 = {
        rules = {
            -- ears prop (slot 2), drawable 1, any texture
            { preset = 'left_earpiece', props = { [2] = { 1 } } },
            -- accessory component (slot 7), drawables 1 or 2 any texture, drawable 3 only texture 0
            { preset = 'shoulder', components = { [7] = { 1, 2, [3] = { 0 } } } },
        },
    },
    mp_f_freemode_01 = {
        rules = {},
    },
},
```

Slot entries: `{ 1, 2 }` matches drawables 1 and 2 with any texture; `[3] = { 0, 1 }` matches drawable 3 with texture 0 or 1.

Scripts can force the headset on or off with the `setRadioHeadset` export (see [Developers](08-developers.md)).

## Animations

`config/animations.lua` sets the pose while the radio is focused and the animation while talking.

| Key | Default | Meaning |
|-----|---------|---------|
| `Enabled` | `true` | Animations and props on or off. |
| `AllowPlayerSelection` | `true` | Players can pick their talk animation with the command. |
| `Command` | `'radioanim'` | Command that opens the animation menu. |
| `Open` | clipboard pose | Pose while the radio is focused (looking at the screen). |
| `Presets` | `handheld` | Named sets of talk animations. |
| `Peds` | | Default preset and clothing rules per ped model. |

An animation entry:

```lua
{
    label = 'Handheld (Left)',
    dict = 'radiopose1@anims',
    name = 'radiopose1_clip',
    weaponSkip = true,          -- skipped while the player holds a weapon
    prop = {
        bone = 18905,
        pos = vec3(0.121, 0.039, 0.017),
        rot = vec3(-106.74, -13.64, -9.81),
        -- model = 'prop_...'   -- optional, default: the radio model's own prop
    },
},
```

The prop in the hand is the radio model's own prop (`propModel` in its `data.json`) unless the animation sets `prop.model`. Props are created on every client from a state bag, so they work on servers with `sv_entityLockdown strict`.

Which preset plays when talking:

1. The one animation the player picked in `/radioanim` (when `AllowPlayerSelection` is on and Randomise is off).
2. The talk animations of the worn headset preset, if it has any.
3. The preset the player picked in `/radioanim`.
4. The first matching clothing rule in `Peds` (same rule format as the headset, with `preset` naming an animation preset), else the ped's `default`.

From a preset a random animation plays on every press.

`/radioanim` offers Automatic (from clothing), Randomise (a random animation of the preset on every press) and a list of presets to pick one animation from. The choice is saved on the player's PC.

Vehicle seats use their own animations from `config/vehicles.lua` (`Animations.driver` and `Animations.passenger`).

The radio UI, talk animation and prop are put away when the player dies; the radio stays on.