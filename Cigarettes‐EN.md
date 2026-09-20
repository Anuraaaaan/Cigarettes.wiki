[[Русский|Cigarettes‐RU]]

# Cigarette/Vape Configuration

Cigarette and vape configuration files are located in the `plugins/Cigarettes/cigarettes` folder.

You can create multiple .yml files in this folder. The plugin will load all cigarettes and vapes from them.

>**Tip:** You can keep all items in a single file, but if you have a large number of items, it is more convenient to split them across multiple files.

## Creating a Cigarette or Vape

All items are created inside the `cigarettes` section:

```yml
cigarettes:
  winston:
    enabled: true
    name: "Winston"
    material: stick
    ...
```

`winston` is the unique identifier of the item.

The plugin uses this identifier to distinguish cigarettes and vapes, so:

* the identifier must be unique;
* it cannot be used for another item;
* it must not match the identifier of another custom item from the plugin.

>**Important:** The identifier `winston` and the item name `Winston` are two different things. The identifier is used internally by the plugin, while `name` is displayed to the player.

## Basic Settings

### `enabled`

Enables or disables the item.

```yml
enabled: true
```

| **Value** |  **Description**     |
|-----------|:--------------------:|
| `true`    | Item is enabled      |
| `false`   | Item is disabled     |

This is useful if you temporarily want to disable an item without deleting its configuration.

---

### `name`

The item name of the item.

```yml
name: "Winston"
```

You can use standard Minecraft color codes:

```yml
name: "&4Winston"
```

and HEX colors:

```yml
name: "&#AAAAAAWinston"
```

---

### `lore`

The item's description.

```yml
lore:
  - "&#AAAAAAClassic Winston cigarette"
  - "&#C49494Light smoke hides heavy thoughts"
```

You can use multiple lines.

If no description is required, you can omit the parameter or specify an empty list: `lore: []`.

---

### `material`

The base Minecraft item used to create the cigarette or vape.

For example: 

```yml
material: paper
```

It is recommended to use an item that does not perform any action when clicked, such as `stick`.

---

### `max_stack_size`

The maximum stack size of the item.

```yml
max_stack_size: 64
```

Allowed values: **1 to 99**.

If the selected `material` cannot be stacked, the stack size will be `1`.

If this parameter is not specified, the maximum stack size of the base item is used.

---

### `consume_seconds`

The time required to consume the cigarette or vape, in seconds.

For example:

```yml
consume_seconds: 1.5
```

means that using the item will take 1.5 seconds.

Default: `1.0`.

---

### `animation`

The animation played while consuming the item.

```yml
animation: TOOT_HORN
```

The following vanilla Minecraft animations are available: _NONE, EAT, DRINK, BLOCK, BOW, SPEAR, CROSSBOW, SPYGLASS, TOOT_HORN, BRUSH, BUNDLE_.

If you are not using a custom resource pack with a cigarette or vape model, it is recommended to use `EAT` or `DRINK`.

The default value is `TOOT_HORN`.

---

### `cooldown_seconds`

The cooldown time after using the item.

```yml
cooldown_seconds: 1.0
```

If no cooldown is required, set:

```yml
cooldown_seconds: 0
```

or omit the parameter.

## Nicotine and Addiction

### `nicotine`

The amount of nicotine the player receives after using the cigarette or vape.

```yml
nicotine: 3.3
```

Default: `1`.

The higher the value, the more nicotine the player receives per use.

---

### `addiction`

The amount of addiction gained by the player after use.

```yml
addiction: 0.5
```

Default: `0.2`.

## Models

### `models`

The `models` section controls how the item's model changes while it is being used.

```yml
models:
  default_item_model: "minecraft:stick"
  default_custom_model_data: "winston"

  remaining_item_models:
    100: "minecraft:soul_torch"
    75: "minecraft:copper_torch"
    50: "minecraft:torch"
    25: "minecraft:redstone_torch"

  remaining_custom_model_data:
    100: "one"
    75: "two"
    50: "three"
    25: "four"
```

All parameters inside `models` are optional.

You can use only the settings you need.

---

### `default_item_model`

Sets the `item_model` for the item's default state — for example, an unlit cigarette.

```yml
models:
  default_item_model: "minecraft:stick"
```

---

### `default_custom_model_data`

Sets the `custom_model_data` for the item's default state.

```yml
models:
  default_custom_model_data: "winston"
```

The value must be a string.

>**Note:** If you are using a resource pack, `custom_model_data` can be used to switch between item models.

---

### `remaining_item_models`

Allows you to change the `item_model` based on the remaining cigarette burn time or the number of puffs remaining in a vape.

```yml
models:
  remaining_item_models:
    100: "minecraft:soul_torch"
    75: "minecraft:copper_torch"
    50: "minecraft:torch"
    25: "minecraft:redstone_torch"
```

The number represents the percentage of the item's remaining resource.

The string after the number is the `item_model` that will be used.

---

### `remaining_custom_model_data`

Works similarly to `remaining_item_models`, but changes the `custom_model_data`.

```yml
models:
  remaining_custom_model_data:
    100: "one"
    75: "two"
    50: "three"
    25: "four"
```

The number represents the percentage of the remaining resource, while the string is the `custom_model_data` value. Values must be strings.

---

### Which Model Settings Should You Use?

The `models` section can be configured in almost any combination.

For example, you can use only:

```yml
models:
  default_item_model: "minecraft:stick"
  remaining_custom_model_data:
    100: "one"
    75: "two"
    50: "three"
    25: "four"
```

Or only custom_model_data:

```yml
models:
  default_custom_model_data: "winston"
  remaining_custom_model_data:
    100: "one"
    75: "two"
    50: "three"
    25: "four"
```

You can also use all four parameters at the same time.

>**Tip:** If you are using a resource pack, combining `default_item_model` with `remaining_custom_model_data` can be a convenient option. This way, you do not need to create a separate `item_model` for every item state.

If you do not need model changes, you can remove the entire `models` section.

## Cigarettes

To create a cigarette, you need to use the `burn` section.

```yml
burn:
  burn_duration: 60
  burn_time_reduction_per_puff: 10
  require_ignition: true
```

The parameters in this section control how the cigarette burns.

---

### `burn_duration`

The total lifetime of the cigarette after it is lit.

```yml
burn:
  burn_duration: 60
```

In this example, the cigarette will burn for 60 seconds.

---

### `burn_time_reduction_per_puff`

The number of seconds removed from the remaining burn time after one puff.

```yml
burn:
  burn_time_reduction_per_puff: 10
```

For example, if 60 seconds remain, a puff with a value of 10 will leave:

`60 - 10 = 50 seconds`

---

### `require_ignition`

Determines whether the cigarette must be lit before it can be used.

```yml
burn:
  require_ignition: true
```

| **Value** |     **Description**                        |
|-----------|:------------------------------------------:|
| `true`    | The cigarette must be lit                  |
| `false`   | The cigarette can be used without lighting |

## Vapes

To create a vape, use the `puffs` section.

```yml
puffs:
  max_puffs: 100
  keep_after_depletion: true
  refill_sound: "minecraft:block.brewing_stand.brew, 2, 1.1"
  refill_items:
    ...
```

The parameters in this section control the number of puffs and how the vape is refilled.

---

### `max_puffs`

The maximum number of puffs the vape can hold.

```yml
puffs:
  max_puffs: 100
```

For example, with a value of `100`, a fully charged vape has 100 puffs.

---

### `keep_after_depletion`

Determines what happens to the vape when the number of remaining puffs reaches `0`.

```yml
puffs:
  keep_after_depletion: true
```

| **Value** |     **Behavior**                                         |
|-----------|:--------------------------------------------------------:|
| `true`    | The vape remains with the player and can be refilled     |
| `false`   | The vape disappears and the player receives `return_item`|

---

### `refill_sound`

The sound played when the vape is refilled.

```yml
puffs:
  refill_sound: "minecraft:block.brewing_stand.brew, 2, 1.1"
```

Format: _sound name, volume, pitch_

For example: `minecraft:block.brewing_stand.brew, 2, 1.1`,

where:

* `minecraft:block.brewing_stand.brew` — the sound name;
* `2` — volume;
* `1.1` — pitch.

---

### `refill_items`

A list of items that can be used to refill the vape.

```yml
puffs:
  refill_items:
    apple:
      restored_puffs: 1

    apple_e_liquid:
      restored_puffs: 3
      return_item: glass_bottle

    cigarettes:apple_e_liquid:
      restored_puffs: 2
      return_item: cigarettes:bottle
```

Each item is a separate entry. You can use an **ItemsAdder** item by specifying its namespace and ID, for example: `cigarettes:apple_e_liquid` and `cigarettes:bottle`.

`restored_puffs`

The number of puffs restored by the item.

```yml
apple:
  restored_puffs: 1
```

In this example, an apple restores `1` puff.

`return_item`

An optional parameter.

Specifies the item that will be returned to the player after using the refill item.

```yml
apple_e_liquid:
  restored_puffs: 3
  return_item: glass_bottle
```

For example, the player uses the liquid, receives `3` puffs, and gets a `glass_bottle` back instead of the consumed item.

## Required Item Type

Every item must be either a cigarette or a vape.

Cigarettes use `burn`, while vapes use `puffs`.

Therefore, the configuration must contain only one of these sections.

>**Important:** If neither `burn` nor `puffs` is specified, the item will not be created. If both sections are specified, the item will also not be created.

## General Settings

The following parameters can be used for both cigarettes and vapes.

---

### `return_item`

The item the player receives after completely using a cigarette or vape.

```yml
return_item: "winston_butt"
```

For vapes, this parameter is used when `keep_after_depletion: false`.

For cigarettes, it is used after the cigarette has completely burned out.

## Particles

### `particles`

Creates particles while smoking.

```yml
particles:
  - "CAMPFIRE_COSY_SMOKE, 0.5, -0.25, 10, 0, 0, 0, 0.1"
  - "DUST, 1, -0.25, 10, 0.1, 0.1, 0.1, 0.1, 255, 28, 43, 2"
```

Supported particles: _SMOKE, LARGE_SMOKE, WHITE_SMOKE, CAMPFIRE_SIGNAL_SMOKE, CAMPFIRE_COSY_SMOKE, ASH, CLOUD, FLAME, SMALL_FLAME, DUST_.

**`Regular Particles`**

Format: _particle, forward offset, height, count, offsetX, offsetY, offsetZ, speed_.

For example:

```yml
particles:
  - "CAMPFIRE_COSY_SMOKE, 0.5, -0.25, 10, 0, 0, 0, 0.1"
```

**`DUST`**

For `DUST`, the color and size are also specified: _particle, forward offset, height, count, offsetX, offsetY, offsetZ, speed, R, G, B, size_.

For example:

```yml
particles:
  - "DUST, 1, -0.25, 10, 0.1, 0.1, 0.1, 0.1, 255, 28, 43, 2"
```

where:

* `R` — red channel;
* `G` — green channel;
* `B` — blue channel;
* size - particle size, which can range from 0.01 to 4.0.

>**Note:** The height is specified relative to the player's eye level. You can determine the eye-level position using `F3 + B`.

## Effects

### `effects`

Applies potion effects to the player after using a cigarette or vape.

```yml
effects:
  - "regeneration, 60, 0"
  - "fire_resistance, 30, 1"
```

Format: _effect name, duration, level._.

For example:

```yml
effects:
  - "regeneration, 60, 0"
```

means:

* effect: `regeneration`;
* duration: `60` seconds;
* level: `0`.

>**Important:** Effect levels in the configuration start at 0. Therefore, `0` corresponds to Level I in Minecraft, while `1` corresponds to Level II.

## Sounds

### `sounds`

Allows you to configure sounds for different cigarette actions.

```yml
sounds:
  ignite: "minecraft:item.flintandsteel.use, 2, 1.1"
  extinguish: "minecraft:block.fire.extinguish, 2, 1.3"
  puff: "minecraft:block.blastfurnace.fire_crackle, 2, 1.5"
```

Format: _sound name, volume, pitch_.

The following events are available:

| **Parameter** |     **When it plays**             |
|--------------|:----------------------------------:|
| `ignite`     | When the cigarette is lit          |
| `extinguish` | When the cigarette is extinguished |
| `puff`       | When smoking / taking a puff       |

## Examples

Below is an example configuration for a cigarette and a vape:

```yml
cigarettes:
  winston:
    enabled: true

    name: "&#AAAAAAWinston"

    lore:
      - "&#AAAAAAClassic Winston cigarette"
      - "&#C49494Light smoke hides heavy thoughts"

    material: stick
    max_stack_size: 64

    consume_seconds: 1.0
    animation: EAT
    cooldown_seconds: 1.0

    nicotine: 3.3
    addiction: 0.5

    models:
      default_item_model: "minecraft:stick"

      remaining_item_models:
        100: "minecraft:soul_torch"
        75: "minecraft:copper_torch"
        50: "minecraft:torch"
        25: "minecraft:redstone_torch"

    burn:
      burn_duration: 60
      burn_time_reduction_per_puff: 5
      require_ignition: true

    return_item: "winston_butt"

    particles:
      - "CAMPFIRE_COSY_SMOKE, 0.5, -0.25, 10, 0, 0, 0, 0.1"

    effects:
      - "regeneration, 60, 0"

    sounds:
      ignite: "minecraft:item.flintandsteel.use, 2, 1.1"
      extinguish: "minecraft:block.fire.extinguish, 2, 1.3"
      puff: "minecraft:block.blastfurnace.fire_crackle, 2, 1.5"

  apple_vape:
    enabled: true

    name: "&#ff3a47Apple Vape"

    material: stick
    max_stack_size: 1

    consume_seconds: 1.2
    animation: TOOT_HORN

    nicotine: 2.3
    addiction: 0.3

    models:
      default_item_model: "cigarettes:vape"

      remaining_custom_model_data:
        100: "one"
        83: "two"
        66: "three"
        49: "four"
        32: "five"
        15: "six"
        0: "seven"

    puffs:
      max_puffs: 200
      keep_after_depletion: true

      refill_sound: "minecraft:block.brewing_stand.brew, 2, 1.1"
      refill_items:
        apple_e_liquid:
          restored_puffs: 10

    particles:
      - "DUST, 1, -0.25, 10, 0.1, 0.1, 0.1, 0.1, 255, 28, 43, 2"

    effects:
      - "regeneration, 60, 0"
      - "fire_resistance, 30, 1"

    sounds:
      ignite: "minecraft:block.copper_bulb.turn_on, 1, 1"
      extinguish: "minecraft:block.fire.extinguish, 1, 1.3"
      puff: "minecraft:entity.breeze.inhale, 1, 0.7"
```