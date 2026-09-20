[[Русский|Recipes‐RU]]

# Recipe Configuration

Recipe configuration files are located in the `plugins/Cigarettes/recipes` folder.

You can create multiple .yml files in this folder. The plugin will load all recipes from them.

>**Tip:** You can keep all recipes in a single file, but if you have a large number of recipes, it is more convenient to split them across multiple files.

## Creating Recipes

All recipes are created inside the `recipes` section:

```yml
recipes:
  winston:
    enabled: true
    shaped: false
    ...
```

`winston` is the unique identifier of the recipe.

The plugin uses this identifier to create the recipe, so:

* the identifier must be unique;
* it cannot be used for another recipe.

The recipe is registered with the `cigarettes` namespace, so its full Minecraft identifier will be `cigarettes:winston`.


## Basic Settings

### `enabled`

Enables or disables the recipe.

```yml
enabled: true
```

| **Value** |    **Description**  |
|-----------|:-------------------:|
| `true`    | Recipe is enabled   |
| `false`   | Recipe is disabled  |

This is useful if you temporarily want to disable a recipe without deleting its configuration.

---

### `result`

Specifies the item the player receives after crafting the recipe.

```yml
result: winston
```

The result can be:

* a regular Minecraft item;
* a custom item registered by the plugin.

---

### `count`

Specifies the number of items received from the recipe.

```yml
count: 1
```

For example:

```yml
result: winston
count: 2
```

After crafting, the player will receive `2` `winston` items.

## Recipe Types

The plugin supports two types of recipes:

* **shaped** — the arrangement of ingredients matters;
* **shapeless** — the arrangement of ingredients does not matter.

The recipe type is determined by the `shaped` parameter.

---

### `shaped`

```yml
shaped: true
```

| **Value** |  **Description** |
|-----------|:----------------:|
| `true`    | Shaped recipe    |
| `false`   | Shapeless recipe |

---

## Shaped Recipes

A shaped recipe uses `shaped: true`.

For example:

```yml
shaped: true

ingredients:
  p: paper
  t: tobacco

pattern:
  - "ppp"
  - "ttt"
  - "ppp"
```

Here:

* `p` represents the `paper` ingredient;
* `t` represents the `tobacco` ingredient.

The `pattern` determines how these ingredients are arranged.

### `ingredients`

For a shaped recipe, `ingredients` contains mappings between characters and items:

```yml
ingredients:
  p: paper
  t: tobacco
```

The character used in the `pattern` is specified on the left, and the corresponding ingredient is specified on the right.

> **Important:** All characters used in the `pattern` must be specified in `ingredients`.

### `pattern`

`pattern` determines the arrangement of ingredients in the crafting table.

For example:

```yml
pattern:
  - "ppp"
  - "ttt"
  - "ppp"
```

You can also use a smaller pattern:

```yml
pattern:
  - "pp"
  - "tp"
```

You can even create a recipe consisting of a single column:

```yml
pattern:
  - "p"
  - "t"
```

Such a recipe does not require the ingredients to be placed in a specific part of the crafting grid — the player can arrange the ingredients in the required order anywhere within the available crafting grid.

## Shapeless Recipes

For a shapeless recipe, specify `shaped: false`.

In this case, the arrangement of ingredients in the crafting grid does not matter.

For example:

```yml
shaped: false

ingredients:
  paper: 6
  tobacco: 3
```

This means that the recipe requires:

* 6 paper;
* 3 tobacco.

The player can place these items in any order in the crafting grid.

# Recipe Examples

```yml
recipes:
  winston:
    enabled: true
    shaped: true
    ingredients:
      p: paper
      t: tobacco
    pattern:
      - "ppp"
      - "ttt"
      - "ppp"
    result: winston
    count: 1

  apple_e_liquid:
    enabled: true
    shaped: false
    ingredients:
      apple: 2
      glass_bottle: 1
    result: apple_e_liquid
    count: 1
```
