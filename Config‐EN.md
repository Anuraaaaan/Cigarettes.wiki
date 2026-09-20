[[Русский|Config‐RU]]

# Configuration

The `config.yml` file contains the main settings of the Cigarettes plugin.

Here you can configure:

* the language used by the plugin;
* items that can be used to ignite cigarettes;
* how often player data is saved to the database;
* the amount of tolerance gained from smoking;
* the rate at which nicotine, tolerance, and addiction decrease;
* nicotine withdrawal levels and their conditions.

---

### `version`

Specifies the config version. Please do not change this value. This parameter is not currently used.

---

### `lang`

Specifies which language file to use.

The following languages are available by default:

* `ru` — Russian (`ru.yml`);
* `en` — English (`en.yml`).

You can create your own language file. To do this, copy an existing language file, rename it, and translate its contents.

In the configuration, specify the file name without `.yml`. For example, if the file is named `en.yml`, use:

```yml
lang: en
```

---

### `igniters`

A list of items that can be used to ignite cigarettes.

You can specify:

* vanilla Minecraft items;
* items created by this plugin;
* ItemsAdder items.

```yml
igniters:
  - flint_and_steel
  - lighter
  - cigarettes:igniter
```

Each item must be specified on a separate line.

---

### `tolerance`

Determines how much tolerance a player gains after smoking.

The value is used in the following formula: `gained tolerance = cigarette nicotine × tolerance`

For example:

```yml
tolerance: 0.5
```

If a cigarette contains `3.3` nicotine:

`3.3 × 0.5 = 1.65`

The player will gain `1.65` tolerance.

This value applies to all cigarettes and vapes.

---

### `database_update_minutes`

Determines how often player data is saved to the database.

The value is specified in minutes.

```yml
database_update_minutes: 10
```

In this example, the database is updated every `10` minutes.

---

### `nicotine_decay`

The `nicotine_decay` section controls the gradual decrease of:

* nicotine;
* tolerance;
* addiction.

```yml
nicotine_decay:
  nicotine_amount: 1
  nicotine_interval: 120

  tolerance_amount: 1
  tolerance_interval: 1800

  addiction_amount: 1
  addiction_interval: 7200
```

Each value uses two parameters:

* `*_amount` — how much the value decreases by;
* `*_interval` — how many seconds pass before the value decreases.

---

### `*_amount`

The `nicotine_amount`, `tolerance_amount` and `addiction_amount` parameters determine how much the corresponding value decreases by.

For example:

```yml
nicotine_amount: 1
```

means that nicotine decreases by `1`.

---

### `*_interval`

The `nicotine_interval`, `tolerance_interval` and `addiction_interval` parameters determine how many seconds pass before the corresponding value decreases.

For example:

```yml
nicotine_amount: 1
nicotine_interval: 120
```

means that the player's nicotine decreases by `1` every `120 seconds`.

Therefore:

```yml
nicotine_decay:
  nicotine_amount: 1
  nicotine_interval: 120

  tolerance_amount: 1
  tolerance_interval: 1800

  addiction_amount: 1
  addiction_interval: 7200
```

means:

| **Stat**  | **Decrease** | **Interval** |
|-----------|:------------:|--------------|
| Nicotine  |          1   | 120 seconds  |
| Tolerance |          1   | 1800 seconds |
| Addiction |          1   | 7200 seconds |

---

### `nicotine_withdrawal`

The `nicotine_withdrawal` section is used to configure nicotine withdrawal levels.

Each level has:

* withdrawal conditions;
* a delay before the next withdrawal episode;
* random thoughts displayed to the player;
* Minecraft effects.

Example:

```yml
nicotine_withdrawal:
  1:
    conditions:
      min_addiction: 20
      max_nicotine: 15
    withdrawal_delay:
      min_seconds: 15
      max_seconds: 30
    thoughts:
      - "&#78a1b7I want to smoke"
      - "&#9adafcSomething is missing..."
      - "&#1a8bc7I should smoke"
    effects:
      - "slowness, 10, 0"

  2:
    conditions:
      min_addiction: 40
      min_tolerance: 20
      max_nicotine: 10
    withdrawal_delay:
      min_seconds: 10
      max_seconds: 25
    thoughts:
      - "&#ffdc59It gets hard without a cigarette"
      - "&#ffdc59I really want to smoke"
      - "&#ffdc59I need a cigarette."
    effects:
      - "slowness, 15, 2"
```

---

#### **Withdrawal Levels**

The numbers `1`, `2`, and so on represent withdrawal levels.

```yml
nicotine_withdrawal:
  1:
    ...
  2:
    ...
  3:
    ...
```

They are used by the plugin to identify withdrawal levels and make the configuration easier to understand.

You can create as many levels as needed.

---

#### `conditions`

`conditions` defines the nicotine, tolerance, and addiction values required for a particular withdrawal level to occur.

The following conditions are available:

|    **Parameter**  |           **Condition**         |
|-------------------|:-------------------------------:|
| `min_nicotine`    | nicotine ≥ the specified value  |
| `max_nicotine`    | nicotine ≤ the specified value  |
| `min_tolerance`   | tolerance ≥ the specified value |
| `max_tolerance`   | tolerance ≤ the specified value |
| `min_addiction`   | addiction ≥ the specified value |
| `max_addiction`   | addiction ≤ the specified value |

For example:

```yml
conditions:
  min_addiction: 20
  max_nicotine: 15
```

In this case, the conditions are met if:

* addiction ≥ 20;
* nicotine ≤ 15.

##### **Value Range**

You can use both `min_*` and `max_*` for the same stat.

For example:

```yml
conditions:
  min_nicotine: 10
  max_nicotine: 30
```

This means that the player's nicotine must be within the range from `10` to `30`, inclusive: `10 ≤ nicotine ≤ 30`

---

#### `withdrawal_delay`

Determines how long after the previous withdrawal episode the next one can occur.

The time is specified in seconds:

```yml
withdrawal_delay:
  min_seconds: 10
  max_seconds: 25
```

The plugin randomly selects a time between `10` and `25` seconds.

If you do not want the delay to be random, use the same value for both parameters:

```yml
withdrawal_delay:
  min_seconds: 20
  max_seconds: 20
```

In this case, the delay will always be `20` seconds.

---

#### `thoughts`

`thoughts` is a list of messages that are randomly displayed to the player in the ActionBar during withdrawal.

```yml
thoughts:
  - "I want to smoke"
  - "&4Something is missing..."
  - "&#95b4c5I should smoke"
```

Each time withdrawal is triggered, the plugin randomly selects one of the specified thoughts.

---

#### `effects`

`effects` contains a list of Minecraft effects that are applied to the player when withdrawal occurs.

Format: _effect name, duration, level_.

For example:

```yml
effects:
  - "slowness, 10, 0"
```

Here:

* `slowness` — the Slowness effect;
* `10` — the effect duration in seconds;
* `0` — the effect level.

You can specify multiple effects:

```yml
effects:
  - "slowness, 10, 0"
  - "weakness, 10, 0"
```

> **Important:** Effect levels in the configuration start at `0`. Therefore, `0` corresponds to level I in Minecraft, while `1` corresponds to level II.

# Full Example

Below is an example of the main `config.yml` settings:

```yml
version: 1

lang: en

igniters:
  - flint_and_steel
  - fire_charge
  - lighter

tolerance: 0.5

database_update_minutes: 10

nicotine_decay:
  nicotine_amount: 1
  nicotine_interval: 120

  tolerance_amount: 1
  tolerance_interval: 1800

  addiction_amount: 1
  addiction_interval: 7200

nicotine_withdrawal:
  1:
    conditions:
      min_addiction: 20
      max_nicotine: 15
    withdrawal_delay:
      min_seconds: 90
      max_seconds: 120
    thoughts:
      - "&#78a1b7I want to smoke"
      - "&#9adafcSomething is missing..."
      - "&#1a8bc7I should smoke"
    effects:
      - "slowness, 10, 0"

  2:
    conditions:
      min_addiction: 40
      min_tolerance: 20
      max_nicotine: 10
    withdrawal_delay:
      min_seconds: 70
      max_seconds: 100
    thoughts:
      - "&#ffdc59It gets hard without a cigarette"
      - "&#ffdc59I really want to smoke"
      - "&#ffdc59I need a cigarette."
    effects:
      - "slowness, 15, 1"
      - "weakness, 10, 1"
```
