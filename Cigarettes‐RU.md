[[English|Cigarettes‐EN]]

# Конфигурация сигарет/вейпов

Конфигурация сигарет и вейпов находится в папке `plugins/Cigarettes/cigarettes`.

В этой папке можно создавать несколько .yml-файлов. Все сигареты и вейпы из них будут загружены плагином.

>**Совет:** вы можете хранить все предметы в одном файле, но для большого количества предметов удобнее разделить их по нескольким файлам.

## Создание сигареты или вейпа

Все предметы создаются внутри секции `cigarettes`:
```yml
cigarettes:
  winston:
    enabled: true
    name: "Winston"
    material: stick
    ...
```

`winston` — это уникальный идентификатор предмета.

Он используется плагином для определения сигареты или вейпа, поэтому:

* идентификатор должен быть уникальным;
* его нельзя использовать для другого предмета;
* он не должен совпадать с идентификатором другого кастомного предмета плагина.

>**Важно:** идентификатор `winston` и отображаемое имя `Winston` — это разные вещи. Идентификатор используется плагином, а `name` устанавливается предмету.

## Основные настройки

### `enabled`

Включает или отключает предмет.

```yml
enabled: true
```

| **Значение** |     **Описание**     |
|--------------|:--------------------:|
| `true`       | Предмет включен      |
| `false`      | Предмет отключён     |

Это удобно, если вы временно хотите отключить предмет, не удаляя его конфигурацию.

---

### `name`

Отображаемое название предмета.

```yml
name: "Winston"
```

Можно использовать обычные цвета Minecraft:

```yml
name: "&4Winston"
```

и HEX-цвета:

```yml
name: "&#AAAAAAWinston"
```

---

### `lore`

Описание предмета.

```yml
lore:
  - "&#AAAAAAКлассическая сигарета Winston"
  - "&#C49494Лёгкий дым скрывает тяжёлые мысли"
```

Можно использовать несколько строк.

Если описание не требуется, параметр можно не указывать или указать пустой список `lore: []`.

---

### `material`

Базовый Minecraft-предмет, который используется для создания сигареты или вейпа.

Например: 

```yml
material: paper
```

Лучше поставить предмет, который ничего не делает при клике им, к примеру `stick`.

---

### `max_stack_size`

Максимальный размер стака предмета.

```yml
max_stack_size: 64
```

Допустимые значения: **от 1 до 99**.

Если выбранный `material` не может складываться в стак, размер стака будет равен `1`.

Если параметр не указан, используется максимальный размер стака базового предмета.

---

### `consume_seconds`

Время употребления сигареты или вейпа в секундах.

Например:

```yml
consume_seconds: 1.5
```

означает, что употребление предмета займёт 1,5 секунды.

По умолчанию: `1.0`.

---

### `animation`

Анимация, которая воспроизводится во время употребления предмета.

```yml
animation: TOOT_HORN
```

Доступны ванильные анимации Minecraft: _NONE, EAT, DRINK, BLOCK, BOW, SPEAR, CROSSBOW, SPYGLASS, TOOT_HORN, BRUSH, BUNDLE_.

Если вы не используете собственный ресурс-пак с моделью сигареты или вейпа, рекомендуется использовать `EAT` или `DRINK`.

По умолчанию используется `TOOT_HORN`.

---

### `cooldown_seconds`

Время перезарядки предмета после использования.

```yml
cooldown_seconds: 1.0
```

Если перезарядка не нужна, установите:

```yml
cooldown_seconds: 0
```

или не указывайте параметр.

## Никотин и зависимость

### `nicotine`

Количество никотина, которое получает игрок после употребления сигареты или вейпа.

```yml
nicotine: 3.3
```

По умолчанию: `1`.

Чем выше значение, тем больше никотина получает игрок за одно употребление.

---

### `addiction`

Количество зависимости, которое получает игрок после употребления.

```yml
addiction: 0.5
```

По умолчанию: `0.2`.

## Модели

### `models`

Блок `models` отвечает за изменение модели предмета во время его использования.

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

Все параметры внутри `models` являются необязательными.

Вы можете использовать только те настройки, которые вам необходимы.

---

### `default_item_model`

Устанавливает `item_model` для предмета в состоянии по умолчанию — например, для незажжённой сигареты.

```yml
models:
  default_item_model: "minecraft:stick"
```

---

### `default_custom_model_data`

Устанавливает `custom_model_data` для предмета в состоянии по умолчанию.

```yml
models:
  default_custom_model_data: "winston"
```

Значение должно быть строкой.

>**Примечание:** если вы используете ресурс-пак, `custom_model_data` можно использовать для переключения моделей предмета.

---

### `remaining_item_models`

Позволяет менять `item_model` в зависимости от оставшегося времени использования сигареты или количества затяжек вейпа.

```yml
models:
  remaining_item_models:
    100: "minecraft:soul_torch"
    75: "minecraft:copper_torch"
    50: "minecraft:torch"
    25: "minecraft:redstone_torch"
```

Число — это процент оставшегося ресурса предмета.

Строка после числа — используемая `item_model`.

---

### `remaining_custom_model_data`

Работает аналогично `remaining_item_models`, но изменяет `custom_model_data`.

```yml
models:
  remaining_custom_model_data:
    100: "one"
    75: "two"
    50: "three"
    25: "four"
```

Число — процент оставшегося ресурса, строка — значение `custom_model_data`. Значения должны быть строками.

---

### Какие настройки моделей использовать?

Блок `models` можно настроить практически в любой комбинации.

Например, можно использовать только:

```yml
models:
  default_item_model: "minecraft:stick"
  remaining_custom_model_data:
    100: "one"
    75: "two"
    50: "three"
    25: "four"
```

Или только custom_model_data:

```yml
models:
  default_custom_model_data: "winston"
  remaining_custom_model_data:
    100: "one"
    75: "two"
    50: "three"
    25: "four"
```

Также можно одновременно использовать все четыре параметра.

>**Совет:** если вы используете ресурс-пак, удобным вариантом может быть сочетание `default_item_model` и `remaining_custom_model_data`. В таком случае не обязательно создавать отдельный `item_model` для каждого состояния предмета.

Если изменение моделей вам не требуется, блок `models` можно полностью удалить.

## Сигареты

Для создания сигареты необходимо использовать блок `burn`.

```yml
burn:
  burn_duration: 60
  burn_time_reduction_per_puff: 10
  require_ignition: true
```

Параметры этого блока отвечают за горение сигареты.

---

### `burn_duration`

Общее время жизни сигареты после поджигания.

```yml
burn:
  burn_duration: 60
```

В данном примере сигарета будет гореть 60 секунд.

---

### `burn_time_reduction_per_puff`

Количество секунд, на которое уменьшается оставшееся время горения после одной затяжки.

```yml
burn:
  burn_time_reduction_per_puff: 10
```

Например, если осталось 60 секунд, после затяжки с настройкой 10 останется:

`60 - 10 = 50 секунд`

---

### `require_ignition`

Определяет, нужно ли сначала поджечь сигарету.

```yml
burn:
  require_ignition: true
```

| **Значение** |     **Описание**                           |
|--------------|:------------------------------------------:|
| `true`       | Сигарету необходимо поджечь                |
| `false`      | Сигарету можно использовать без поджигания |

## Вейпы

Для создания вейпа используется блок `puffs`.

```yml
puffs:
  max_puffs: 100
  keep_after_depletion: true
  refill_sound: "minecraft:block.brewing_stand.brew, 2, 1.1"
  refill_items:
    ...
```

Параметры этого блока отвечают за количество затяжек и пополнение вейпа.

---

### `max_puffs`

Максимальное количество затяжек вейпа.

```yml
puffs:
  max_puffs: 100
```

Например, при значении `100` полностью заправленный вейп имеет 100 затяжек.

---

### `keep_after_depletion`

Определяет, что происходит с вейпом после того, как количество затяжек достигнет `0`.

```yml
puffs:
  keep_after_depletion: true
```

| **Значение** |     **Поведение**                            |
|--------------|:--------------------------------------------:|
| `true`       | Вейп остаётся у игрока и его можно пополнить |
| `false`      | Вейп исчезает, а игрок получает `return_item`|

---

### `refill_sound`

Звук, который воспроизводится при пополнении вейпа.

```yml
puffs:
  refill_sound: "minecraft:block.brewing_stand.brew, 2, 1.1"
```

Формат: _название звука, громкость, pitch_

Например: `minecraft:block.brewing_stand.brew, 2, 1.1`,

где:

* `minecraft:block.brewing_stand.brew` — название звука;
* `2` — громкость;
* `1.1` — pitch.

---

### `refill_items`

Список предметов, которыми можно пополнить вейп.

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

Каждый предмет является отдельной записью. Можно использовать предмет из **ItemsAdder**, написав его namespace и название, к примеру: `cigarettes:apple_e_liquid` и `cigarettes:bottle`.

`restored_puffs`

Количество затяжек, которое восстанавливает предмет.

```yml
apple:
  restored_puffs: 1
```

В данном примере яблоко восстанавливает `1` затяжку.

`return_item`

Необязательный параметр.

Определяет предмет, который будет возвращён игроку после использования предмета для заправки.

```yml
apple_e_liquid:
  restored_puffs: 3
  return_item: glass_bottle
```

Например, игрок использует жидкость, получает `3` затяжки, а вместо использованного предмета ему возвращается `glass_bottle`.

## Обязательный тип предмета

Каждый предмет должен быть либо сигаретой, либо вейпом.

Для сигареты используется `burn`, а для вейпа используется `puffs`.

То есть конфигурация должна содержать только один из этих блоков.

>**Важно:** если не указать ни `burn`, ни `puffs`, предмет не будет создан. Также если указать оба блока, то предмет также не будет создан.

## Общие настройки

Следующие параметры могут использоваться как для сигарет, так и для вейпов.

---

### `return_item`

Предмет, который игрок получает после полного использования сигареты или вейпа.

```yml
return_item: "winston_butt"
```

Для вейпа этот параметр используется, если `keep_after_depletion: false`.

Для сигареты он используется после того, как сигарета полностью истлеет.

## Партиклы

### `particles`

Создаёт частицы во время курения.

```yml
particles:
  - "CAMPFIRE_COSY_SMOKE, 0.5, -0.25, 10, 0, 0, 0, 0.1"
  - "DUST, 1, -0.25, 10, 0.1, 0.1, 0.1, 0.1, 255, 28, 43, 2"
```

Поддерживаются: _SMOKE, LARGE_SMOKE, WHITE_SMOKE, CAMPFIRE_SIGNAL_SMOKE, CAMPFIRE_COSY_SMOKE, ASH, CLOUD, FLAME, SMALL_FLAME, DUST_.

**`Обычные частицы`**

Формат: _частица, смещение вперёд, высота, количество, offsetX, offsetY, offsetZ, скорость_.

Например:

```yml
particles:
  - "CAMPFIRE_COSY_SMOKE, 0.5, -0.25, 10, 0, 0, 0, 0.1"
```

**`DUST`**

Для `DUST` дополнительно указываются цвет и размер: _частица, смещение вперёд, высота, количество, offsetX, offsetY, offsetZ, скорость, R, G, B, размер_.

Например:

```yml
particles:
  - "DUST, 1, -0.25, 10, 0.1, 0.1, 0.1, 0.1, 255, 28, 43, 2"
```

где:

* `R` — красный канал;
* `G` — зелёный канал;
* `B` — синий канал;
* размер - размер частицы, который может находиться в диапазоне от 0.01 до 4.0.

>**Примечание:** высота указывается относительно уровня взгляда игрока. Определить положение уровня взгляда можно с помощью `F3 + B`.

## Эффекты

### `effects`

Выдаёт игроку эффекты после употребления сигареты или вейпа.

```yml
effects:
  - "regeneration, 60, 0"
  - "fire_resistance, 30, 1"
```

Формат: _название эффекта, длительность, уровень_.

Например:

```yml
effects:
  - "regeneration, 60, 0"
```

означает:

* эффект: `regeneration`;
* длительность: `60` секунд;
* уровень: `0`.

>**Важно:** в конфигурации уровни эффектов начинаются с `0`. Поэтому `0` соответствует **I уровню** в Minecraft, а **1** — **II уровню**.

## Звуки

### `sounds`

Позволяет настроить звуки для различных действий с сигаретой.

```yml
sounds:
  ignite: "minecraft:item.flintandsteel.use, 2, 1.1"
  extinguish: "minecraft:block.fire.extinguish, 2, 1.3"
  puff: "minecraft:block.blastfurnace.fire_crackle, 2, 1.5"
```

Формат: _название звука, громкость, pitch_.

Доступны следующие события:

| **Параметр** |     **Когда воспроизводится** |
|--------------|:-----------------------------:|
| `ignite`     | При поджигании сигареты       |
| `extinguish` | При тушении сигареты          |
| `puff`       | При курении / затяжке         |

## Примеры

Ниже приведён пример конфигурации сигареты и вейпа:

```yml
cigarettes:
  winston:
    enabled: true

    name: "&#AAAAAAWinston"

    lore:
      - "&#AAAAAAКлассическая сигарета Winston"
      - "&#C49494Лёгкий дым скрывает тяжёлые мысли"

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

    name: "&#ff3a47Яблочный вейп"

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