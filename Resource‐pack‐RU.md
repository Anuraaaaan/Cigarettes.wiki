[[English|Resource‐pack‐EN]]

# Создание ресурс-пака

Cigarettes позволяет использовать собственные модели и текстуры для сигарет, вейпов и других кастомных предметов.

Плагин не создаёт ресурс-пак автоматически и не устанавливает его игрокам при подключении к серверу. Вы самостоятельно создаёте ресурс-пак, добавляете в него необходимые модели и текстуры, а затем устанавливаете его на клиент.

При желании ресурс-пак можно создавать и распространять с помощью других плагинов, например ItemsAdder. В таком случае плагин может автоматически отправлять ресурс-пак игрокам при подключении к серверу.

В этой статье описывается создание ресурс-пака вручную, без использования дополнительных плагинов.

> Важно: инструкция предназначена для Minecraft Java Edition 1.21.4 и выше. В этих версиях используется новая система `item_model`, поэтому структура ресурс-пака отличается от старых версий Minecraft.

## Как Cigarettes использует модели

У каждого предмета Cigarettes можно указать `item_model`.

Например:

```yml
models:
  default_item_model: "cigarettes:classic_cigarette"
```

Значение `cigarettes:classic_cigarette` означает, что Minecraft должен использовать файл:

```
assets/
└── cigarettes/
    └── items/
        └── classic_cigarette.json
```

Даже если `item_model` не указан в конфигурации Cigarettes, предмет всё равно будет иметь модель — Minecraft использует `item_model` базового предмета.

Поэтому для собственных сигарет и вейпов рекомендуется указывать свой `default_item_model`.

## Обычная модель предмета

Сначала создайте обычную модель сигареты или вейпа в Blockbench.

Например, модель: `classic_cigarette.json`

Для неё можно создать соответствующий `item_model`:

```
assets/cigarettes/items/classic_cigarette.json
```

Простейший вариант:

```json
{
  "model": {
    "type": "minecraft:model",
    "model": "cigarettes:item/classic_cigarette/classic_cigarette"
  }
}
```

После этого в конфигурации Cigarettes:

```yml
models:
  default_item_model: "cigarettes:classic_cigarette"
```

Minecraft будет использовать указанную модель предмета.

## Модель во время использования предмета

Для сигарет/вейпов и предметов с использованием можно использовать анимацию `TOOT_HORN`.

Она позволяет использовать предмет подобно козьему рогу.

Однако обычная модель предмета не всегда будет правильно отображаться во время использования.

Например, модель может:

* исчезнуть с экрана;
* оказаться слишком далеко от центра;
* отображаться неподвижно.

Чтобы исправить это, необходимо создать отдельную модель для использования предмета.

## Создание модели для использования

Сначала скопируйте обычную модель, которую вы создали для предмета, который используется. В моём случае это `classic_cigarette_1.json`. Создайте её копию, например `use_classic_cigarette_1.json`.

После этого откройте модель в Blockbench и настройте её отображение.

В разделе Display настройте положение модели для:

* First Person Right Hand;
* First Person Left Hand.

Модель должна находиться примерно в центре экрана, подобно козьему рогу.

При необходимости также можно настроить отображение от третьего лица:

* Third Person Right Hand;
* Third Person Left Hand.

Для удобства настройки можно временно повернуть руку на 90 градусов. Это помогает проще определить положение модели.

> **Примечание:** полностью повторить положение руки козьего рога в Blockbench у меня не вышло. То есть повернуть её также поближе ко рту, как это при анимации козьего рога. Поэтому положение модели придётся подобрать самостоятельно.

Так выглядят `classic_cigarette_1` и `use_classic_cigarette_1` в Blockbench:

![classic_cigarette_1 и use_classic_cigarette_1 в Blockbench](https://github.com/user-attachments/assets/88056824-5565-4b6e-85e3-2e75625cbb12)




## Использование `minecraft:using_item`

После создания второй модели необходимо изменить `item_model`.

Для этого используется:

```json
"type": "minecraft:condition",
"property": "minecraft:using_item"
```

Это условие позволяет определить, используется ли предмет игроком прямо сейчас.

Например:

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

В результате:

* когда предмет не используется, отображается `classic_cigarette_1`;
* когда предмет используется, отображается: `use_classic_cigarette_1`.

Таким образом, при использовании сигареты её положение можно сделать похожим на положение козьего рога.


## Несколько моделей с `custom_model_data`

Cigarettes также позволяет менять модель предмета в зависимости от его состояния.

Например, у сигареты может быть несколько моделей:

* 100% = `classic_cigarette_1`
* 75% = `classic_cigarette_2`
* 50% = `classic_cigarette_3`
* 25% = `classic_cigarette_4`

Для этого Cigarettes использует `custom_model_data`.

В таком случае недостаточно просто использовать `minecraft:condition`, потому что сначала необходимо определить, какое значение `custom_model_data` имеет предмет, а уже затем проверить, используется ли он.

Для этого используется:

```json
"type": "minecraft:select",
"property": "minecraft:component",
"component": "minecraft:custom_model_data"
```


## Пример `item_model`

Полный пример:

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

Здесь сначала проверяется `custom_model_data`.

Например `one` использует первую пару моделей: `classic_cigarette_1` и `use_classic_cigarette_1`, а: `two` использует вторую: `classic_cigarette_2` и `use_classic_cigarette_2`.

После выбора нужной пары моделей дополнительно проверяется `minecraft:using_item`.

Получается следующая логика:

```
custom_model_data
        │
        ├── one ──► используется?
        │             ├── да  → use_classic_cigarette_1
        │             └── нет → classic_cigarette_1
        │
        └── two ──► используется?
                      ├── да  → use_classic_cigarette_2
                      └── нет → classic_cigarette_2
```


## Подключение модели к Cigarettes

Предположим, файл `item_model` называется `classic_cigarette.json` и находится здесь `assets/cigarettes/items/classic_cigarette.json`.

Тогда его идентификатор `cigarettes:classic_cigarette`.

Укажите его в `default_item_model`:

```yml
models:
  default_item_model: "cigarettes:classic_cigarette"
```

Теперь Cigarettes будет использовать этот `item_model` для сигареты/вейпа. Для кастомного предмета укажите в `item_model`.

Также изменяемости сигареты/вейпа с процентом остатка, можно связать проценты с соответствующими значениями `custom_model_data`:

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

Если вы вообще ничего не понимаете по поводу ресурс паков на новых версиях, то рекомендую посмотреть: 

https://www.youtube.com/watch?v=eGjDxMrwpRk