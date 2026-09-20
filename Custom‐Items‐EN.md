[[Русский|Custom‐Items‐RU]]

# Custom Item Configuration

Custom item configuration files are located in the `plugins/Cigarettes/custom_items` folder.

You can create multiple .yml files in this folder. The plugin will load all custom items from them.

> **Tip:** You can keep all items in a single file, but if you have a large number of items, it is more convenient to split them across multiple files.

## Creating Custom Items

All custom items are created inside the `custom_items` section:

```yml
custom_items:
  winston_butt:
    enabled: true
    name: "Winston Cigarette Butt"
    material: stick
    ...
```

In this example, `winston_butt` is the custom item's identifier.

## Item Identifier

The identifier is used by the plugin to identify a specific custom item.

It must:

* be unique;
* be used for only one item;
* not match the identifier of another custom item.

For example:

```yml
custom_items:
  winston_butt:
    ...
  
  marlboro_butt:
    ...
```

Here, `winston_butt` and `marlboro_butt` are two different identifiers.

## Basic Settings

### `enabled`

Enables or disables the custom item.

```yml
enabled: true
```

| **Value** |  **Description**     |
|-----------|:--------------------:|
| `true`    | Item is enabled      |
| `false`   | Item is disabled     |

If the item is temporarily not needed, you can disable it without deleting its configuration.

---

### `name`

The displayed name of the item.

```yml
name: "Winston Cigarette Butt"
```

You can use standard Minecraft color codes:

```yml
name: "&4Winston Cigarette Butt"
```

and HEX colors:

```yml
name: "&#AAAAAAWinston Cigarette Butt"
```

---

### `lore`

The item's description.

```yml
lore:
  - "&#AAAAAAOnce gave a few minutes of peace."
  - "&#C49494Now, it is only a reminder of them."
```

You can use multiple lines.

If no description is required, you can omit the parameter or specify an empty list: `lore: []`.

---

### `material`

The base Minecraft item used to create the custom item.

For example:

```yml
material: snowball
```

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

### `item_model`

Sets the `item_model` used to display the item.

```yml
item_model: "minecraft:carrot"
```

You can specify either a vanilla Minecraft model or a model provided by a resource pack or another plugin.

---

### `custom_model_data`

Sets the `custom_model_data` for the item.

```yml
custom_model_data: "winston_butt"
```

The value must be a string.

---

## Using the Item

A custom item can be made usable when the player right-clicks with it.

This can be useful, for example, for items that modify the player's stats:

* nicotine;
* tolerance;
* addiction.

The `use_on_right_click` or `consumable` parameters are used for this purpose.

## Modifying Player Stats

Using a custom item can modify the player's stats.

### `nicotine`

The amount of nicotine added to the player after using the item.

```yml
nicotine: -3.3
```

A negative value decreases the nicotine level, while a positive value increases it.

---

### `tolerance`

The amount by which the player's tolerance is changed after using the item.

```yml
tolerance: -1.5
```

A negative value decreases tolerance, while a positive value increases it.

---

### `addiction`

The amount by which the player's addiction is changed after using the item.

```yml
addiction: -0.5
```

A negative value decreases addiction, while a positive value increases it.

---

### `return_item`

The item returned to the player after using the custom item.

```yml
return_item: "paper"
```

## Usage Method

There are two ways to make an item usable:

1. `use_on_right_click` — the item is used immediately when the player right-clicks.
2. `consumable` — the item is used with an animation and sound, like a regular consumable item.

> **Important:** Use only one of these options. Do not specify `use_on_right_click` and `consumable` at the same time.

---

### `use_on_right_click`

Determines whether the item is used when the player right-clicks.

```yml
use_on_right_click: true
```

| **Value**    |     **Description**                     |
|--------------|:---------------------------------------:|
| `true`       | The item is used when right-clicked     |
| `false`      | The item is not used when right-clicked |

If the parameter is not specified, the item will not be used when normally right-clicked.

This option is suitable when the item should activate immediately after clicking, without a consumption animation.

---

### `consumable`

Allows the item to be used with a consumption animation.

```yml
consumable:
  consume_seconds: 1
  animation: EAT
  sound: "minecraft:entity.generic.eat"
  particles: true
```

#### `consume_seconds`

The time required to consume the item, in seconds.

```yml
consume_seconds: 1
```

#### `animation`

The animation played while consuming the item.

```yml
animation: EAT
```

Available vanilla animations: _NONE, EAT, DRINK, BLOCK, BOW, SPEAR, CROSSBOW, SPYGLASS, TOOT_HORN, BRUSH, BUNDLE_.

#### `sound`

The sound played when consuming the item.

```yml
sound: "minecraft:entity.generic.eat"
```

#### `particles`

Determines whether particles are displayed while consuming the item.

| **Value** |     **Description**         |
|-----------|:---------------------------:|
| `true`    | Particles are displayed     |
| `false`   | Particles are not displayed |


# Full Configuration Example

```yml
custom_items:
  winston_butt:
    enabled: true
    name: "&#AAAAAAWinston Cigarette Butt"

    lore:
      - "&#AAAAAAOnce gave a few minutes of peace."
      - "&#C49494Now, it is only a reminder of them."

    material: snowball
    max_stack_size: 64
    item_model: "minecraft:stick"

  nic_off_gum:
    enabled: true
    name: "&#72ff6aAddiction Relief Gum"

    material: stick
    max_stack_size: 64
    item_model: "cigarettes:nic_off_gum"

    nicotine: -2.3
    tolerance: -0.5
    addiction: -0.2

    return_item: "paper"

    consumable:
      consume_seconds: 1.2
      animation: EAT
      sound: "minecraft:entity.generic.eat"
      particles: true
```