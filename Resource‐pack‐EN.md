[[Русский|Resource‐pack‐RU]]

# Creating a Resource Pack

Cigarettes allows you to use custom models and textures for cigarettes, vapes, and other custom items.

The plugin does not create a resource pack automatically or send it to players when they join the server. You create the resource pack yourself, add the required models and textures, and then install it on the client.

If desired, you can create and distribute a resource pack using other plugins, such as ItemsAdder. In this case, the plugin can automatically send the resource pack to players when they join the server.

This article explains how to create a resource pack manually, without using additional plugins.

> **Important:** This guide is intended for Minecraft Java Edition 1.21.4 and later. These versions use the new `item_model` system, so the resource pack structure differs from older Minecraft versions.

## How Cigarettes Uses Models

Each Cigarettes item can have an `item_model` specified.

For example:

```yml
models:
  default_item_model: "cigarettes:classic_cigarette"
```

The value `cigarettes:classic_cigarette` means that Minecraft should use the following file:

```
assets/
└── cigarettes/
    └── items/
        └── classic_cigarette.json
```

Even if `item_model` is not specified in the Cigarettes configuration, the item will still have a model. Minecraft will use the `item_model` of the base item.

Therefore, it is recommended to specify your own `default_item_model` for custom cigarettes and vapes.

## Basic Item Model

First, create a basic cigarette or vape model in Blockbench.

For example, the model can be named `classic_cigarette.json`

You can then create the corresponding `item_model` file:

```
assets/cigarettes/items/classic_cigarette.json
```

The simplest version looks like this:

```json
{
  "model": {
    "type": "minecraft:model",
    "model": "cigarettes:item/classic_cigarette/classic_cigarette"
  }
}
```

Then specify the following in the Cigarettes configuration:

```yml
models:
  default_item_model: "cigarettes:classic_cigarette"
```

Minecraft will use the specified item model.

## Model Used While the Item Is Being Used

For cigarettes, vapes, and other usable items, you can use the `TOOT_HORN` animation.

This animation allows the item to be used similarly to a goat horn.

However, the basic item model may not always be displayed correctly while the item is being used.

For example, the model may:

* disappear from the screen;
* appear too far from the center;
* remain still.

To fix this, you need to create a separate model for the item while it is being used.

## Creating a Model for Item Use

First, copy the basic model you created for the item being used. In my case, the model is `classic_cigarette_1.json`. Create a copy of it, for example `use_classic_cigarette_1.json`.

Then open the model in Blockbench and adjust how it is displayed.

In the Display section, configure the model position for:

* First Person Right Hand;
* First Person Left Hand.

The model should be positioned approximately in the center of the screen, similarly to a goat horn.

If necessary, you can also configure the third-person display:

* Third Person Right Hand;
* Third Person Left Hand.

For easier adjustment, you can temporarily rotate the hand by 90 degrees. This makes it easier to determine the model's position.

> **Note:** I was not able to completely reproduce the goat horn hand position in Blockbench. In particular, I could not rotate it closer to the mouth in the same way as the goat horn animation does. Therefore, you will need to adjust the model position yourself.

This is how `classic_cigarette_1` and `use_classic_cigarette_1` look in Blockbench:

![classic_cigarette_1 и use_classic_cigarette_1 в Blockbench](https://github.com/user-attachments/assets/88056824-5565-4b6e-85e3-2e75625cbb12)

## Using `minecraft:using_item`

After creating the second model, you need to modify the `item_model`.

The following condition is used for this:

```json
"type": "minecraft:condition",
"property": "minecraft:using_item"
```

This condition determines whether the player is currently using the item.

For example:

```json
{
  "model": {
    "type": "minecraft:condition",
    "property": "minecraft:using_item",
    "on_true": {
      "type": "minecraft:model",
      "model": "cigarettes:item/classic_cigarette/use_classic_cigarette_1"
    },
    "on_false": {
      "type": "minecraft:model",
      "model": "cigarettes:item/classic_cigarette/classic_cigarette_1"
    }
  }
}
```

As a result:

* when the item is not being used, `classic_cigarette_1` is displayed;
* when the item is being used, `use_classic_cigarette_1` is displayed.

This allows you to make the cigarette's position while being used resemble the position of a goat horn.


## Multiple Models with `custom_model_data`

Cigarettes also allows you to change an item's model depending on its current state.

For example, a cigarette may have several models:

* 100% = `classic_cigarette_1`
* 75% = `classic_cigarette_2`
* 50% = `classic_cigarette_3`
* 25% = `classic_cigarette_4`

Cigarettes uses `custom_model_data` for this purpose.

In this case, using only `minecraft:condition` is not enough. You must first determine the item's `custom_model_data` value and then check whether the item is being used.

The following condition is used for this:

```json
"type": "minecraft:select",
"property": "minecraft:component",
"component": "minecraft:custom_model_data"
```


## Example of an `item_model`

Here is a complete example:

```json
{
  "model": {
    "type": "minecraft:select",
    "property": "minecraft:component",
    "component": "minecraft:custom_model_data",
    "cases": [
      {
        "when": {
          "strings": [
            "one"
          ]
        },
        "model": {
          "type": "minecraft:condition",
          "property": "minecraft:using_item",
          "on_true": {
            "type": "minecraft:model",
            "model": "cigarettes:item/classic_cigarette/use_classic_cigarette_1"
          },
          "on_false": {
            "type": "minecraft:model",
            "model": "cigarettes:item/classic_cigarette/classic_cigarette_1"
          }
        }
      },
      {
        "when": {
          "strings": [
            "two"
          ]
        },
        "model": {
          "type": "minecraft:condition",
          "property": "minecraft:using_item",
          "on_true": {
            "type": "minecraft:model",
            "model": "cigarettes:item/classic_cigarette/use_classic_cigarette_2"
          },
          "on_false": {
            "type": "minecraft:model",
            "model": "cigarettes:item/classic_cigarette/classic_cigarette_2"
          }
        }
      }
    ],
    "fallback": {
      "type": "minecraft:model",
      "model": "cigarettes:item/classic_cigarette/classic_cigarette"
    }
  }
}
```

Here, `custom_model_data` is checked first.

For example, `one` uses the first pair of models: `classic_cigarette_1` and `use_classic_cigarette_1`. `two` uses the second pair: `classic_cigarette_2` and `use_classic_cigarette_2`.

After the required pair of models is selected, `minecraft:using_item` is checked as well.

The resulting logic is:

```
custom_model_data
        │
        ├── one ──► using_item?
        │             ├── true  → use_classic_cigarette_1
        │             └── false → classic_cigarette_1
        │
        └── two ──► using_item?
                      ├── true  → use_classic_cigarette_2
                      └── false → classic_cigarette_2
```


## Connecting the Model to Cigarettes

Suppose the `item_model` file is named `classic_cigarette.json` and is located at: `assets/cigarettes/items/classic_cigarette.json`.

Its identifier is then: `cigarettes:classic_cigarette`.

Specify it in `default_item_model`:

```yml
models:
  default_item_model: "cigarettes:classic_cigarette"
```

Cigarettes will now use this `item_model` for the cigarette or vape. For a custom item, specify it in `item_model`.

You can also connect the remaining percentage of a cigarette or vape to the corresponding `custom_model_data` values:

```yml
models:
  default_item_model: "cigarettes:classic_cigarette"

  remaining_custom_model_data:
    100: "one"
    75: "two"
    50: "three"
    25: "four"
```

***

If you are completely unfamiliar with resource packs in newer Minecraft versions, I recommend watching the following video:

https://www.youtube.com/watch?v=eGjDxMrwpRk