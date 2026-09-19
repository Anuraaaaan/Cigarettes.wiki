# ItemsAdder Integration

The Cigarettes plugin supports ItemsAdder items as an additional source of items.

The integration is optional: ItemsAdder is not required for Cigarettes to work. If ItemsAdder is installed on the server, Cigarettes will automatically be able to recognize its items wherever ItemsAdder items are supported.

## Supported Uses

ItemsAdder items can be used in the following cases:

* an item used to refill a vape;
* an item returned after using a cigarette or vape;
* an item returned after refilling a vape;
* an item returned after using a custom item;
* an item used to ignite a cigarette.

### Recipes

There is one important limitation: ItemsAdder items cannot be directly specified in recipes created through Cigarettes.

If you want to use an ItemsAdder item in a recipe for a cigarette, vape, or another item, the recipe must be created using ItemsAdder itself.

This is covered in more detail in the [Recipes with ItemsAdder Items](https://github.com/Anuraaaaan/Cigarettes/wiki/_new#%D1%80%D0%B5%D1%86%D0%B5%D0%BF%D1%82%D1%8B-%D1%81-%D0%BF%D1%80%D0%B5%D0%B4%D0%BC%D0%B5%D1%82%D0%B0%D0%BC%D0%B8-itemsadder) section.

## Using ItemsAdder for a Resource Pack

ItemsAdder can also be used to create a resource pack containing item models used by Cigarettes.

Cigarettes does not require the item itself to be created through ItemsAdder. ItemsAdder can be used only to manage the resource pack and its models.

For models to work correctly, you need to follow the ItemsAdder folder structure and have an `items` folder.

For example:

```
plugins/
└── ItemsAdder/
    └── contents/
        └── cigarettes/
            └── resourcepack/
                └── assets/
                    └── cigarettes/
                        ├── items/
                        ├── models/
                        └── textures/
```

In this example, `cigarettes` is the **namespace**.

### What Is a Namespace?

A `namespace` is a namespace used to organize resources.

Simply put, it is the name under which your models, textures, and other resources are stored and identified in the game.

For example, if your namespace is `cigarettes`, a model can have the following identifier: `cigarettes:classic_cigarette`

Here:

* `cigarettes` — namespace;
* `classic_cigarette` — model name.

You can choose the namespace yourself. For example: `cigarettes`, `my_items`, `my_server`, or `custom`.

It is recommended to use one clear and consistent name for all resources related to your addon.

> **Important:** The namespace must match the paths and resource identifiers used by ItemsAdder. If you use `cigarettes` as the namespace, the corresponding models and resources must be located in the `cigarettes` namespace.

For more information about the ItemsAdder folder structure, see the [official ItemsAdder documentation](https://wiki.itemsadder.com/plugin-usage/beginners/configs-and-resourcepack).

## Recipes with ItemsAdder Items

If you want to use an ItemsAdder item in a Cigarettes recipe, the result of that recipe must be created in ItemsAdder.

Let's look at an example using a classic cigarette.

In ItemsAdder, you can create an item as follows:

```yml
info:
  namespace: cigarettes
items:
  classic_cigarette:
    name: Classic cigarette
    nbt: '{components:{"minecraft:custom_data": {"PublicBukkitValues": {"cigarettes:cigarette": "classic_cigarette"}}}}'
    material: stick
    item_model: cigarettes:classic_cigarette
    max_stack_size: 64
```

In this example:

* `namespace: cigarettes` — the ItemsAdder namespace;
* `classic_cigarette` — the item identifier in ItemsAdder;
* `material: stick` — the base Minecraft material;
* `item_model: cigarettes:classic_cigarette` — the item model;
* `max_stack_size: 64` — the maximum stack size.

The most important part here is `nbt`:

```yml
nbt: '{components:{"minecraft:custom_data": {"PublicBukkitValues": {"cigarettes:cigarette": "classic_cigarette"}}}}'
```

### Why Is `nbt` Needed?

This line adds the `custom_data` component to the item, allowing Cigarettes to identify it as an item belonging to the plugin.

In this case, `cigarettes:cigarette` is the key that Cigarettes uses to recognize the item, while `classic_cigarette` is the identifier of the cigarette defined in the Cigarettes configuration.

Therefore, if you have created the following cigarette in Cigarettes:

```yml
cigarettes:
  classic_cigarette:
    ...
```

you need to specify the following in ItemsAdder:

```yml
"cigarettes:cigarette": "classic_cigarette"
```

If you create another cigarette, change the value accordingly:

```yml
"cigarettes:cigarette": "my_cigarette"
```

where `my_cigarette` is the identifier of the corresponding cigarette in the Cigarettes configuration.

## Item Settings

When creating an item in ItemsAdder, it is recommended to use the same basic settings as those configured for the item in Cigarettes, such as:

* material (`material`);
* name (`name`);
* lore (`lore`);
* model (`item_model` or `custom_model_data`);
* maximum stack size (`max_stack_size`);
* the `consumable` custom item setting, if it is enabled for the item.

### Activating and Using the Item

For the active version of a cigarette, vape, or another custom item, Cigarettes will use the settings specified in the Cigarettes configuration.

In other words, ItemsAdder is primarily responsible for creating the item and allowing it to be used in recipes, while the item's behavior and logic continue to be handled by the Cigarettes plugin itself.
