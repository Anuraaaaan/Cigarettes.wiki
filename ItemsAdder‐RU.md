[[English|ItemsAdder‐EN]]

# Интеграция с ItemsAdder

Плагин Cigarettes поддерживает предметы из ItemsAdder в качестве дополнительного источника предметов.

Интеграция является необязательной: ItemsAdder не требуется для работы Cigarettes. Если ItemsAdder установлен на сервере, Cigarettes автоматически сможет распознавать его предметы в тех местах, где это поддерживается.

## Что поддерживается

Предметы ItemsAdder можно использовать в следующих случаях:

* предмет для пополнения бака вейпа;
* возвращаемый предмет сигареты или вейпа;
* предмет, возвращаемый после пополнения бака вейпа;
* предмет, возвращаемый после использования кастомного предмета;
* предмет для поджигания сигареты.

### Рецепты

Есть одно важное ограничение: в рецептах, созданных через Cigarettes, нельзя напрямую указать предмет ItemsAdder.

Если вы хотите использовать предмет ItemsAdder в рецепте сигареты, вейпа или другого предмета, такой рецепт необходимо создавать средствами самого ItemsAdder.

Подробнее это рассмотрено в разделе [Рецепты с предметами ItemsAdder](https://github.com/Anuraaaaan/Cigarettes/wiki/ItemsAdder%E2%80%90RU#%D1%80%D0%B5%D1%86%D0%B5%D0%BF%D1%82%D1%8B-%D1%81-%D0%BF%D1%80%D0%B5%D0%B4%D0%BC%D0%B5%D1%82%D0%B0%D0%BC%D0%B8-itemsadder).

## Использование ItemsAdder для ресурс-пака

ItemsAdder также можно использовать для создания ресурс-пака с моделями предметов, которые используются в Cigarettes.

При этом Cigarettes не требует, чтобы сам предмет обязательно был создан через ItemsAdder. ItemsAdder может использоваться только для управления ресурс-паком и моделями.

Для работы моделей важно соблюдать структуру папок ItemsAdder и иметь папку `items`.

Например:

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

В этом примере `cigarettes` — это **namespace**.

### Что такое namespace?

`namespace` — это пространство имён, которое используется для организации ресурсов.

Проще говоря, это название, под которым ваши модели, текстуры и другие ресурсы будут находиться в игре.

Например, если ваш namespace — `cigarettes`, модель может иметь идентификатор: `cigarettes:classic_cigarette`

Здесь:

* `cigarettes` — namespace;
* `classic_cigarette` — название модели.

Namespace можно выбрать самостоятельно. Например: cigarettes, my_items, my_server, custom.

Рекомендуется использовать одно и то же понятное название для всех ресурсов, относящихся к вашему дополнению.

> **Важно:** namespace должен быть согласован с путями и идентификаторами ресурсов ItemsAdder. Если вы используете `cigarettes` как namespace, соответствующие модели и ресурсы должны находиться в пространстве `cigarettes`.

Подробнее о структуре папок ItemsAdder можно прочитать в [официальной документации ItemsAdder](https://wiki.itemsadder.com/plugin-usage/beginners/configs-and-resourcepack).

## Рецепты с предметами ItemsAdder

Если вы хотите использовать предмет ItemsAdder в рецепте Cigarettes, результат такого рецепта необходимо создать в ItemsAdder.

Рассмотрим пример с классической сигаретой.

В ItemsAdder можно создать предмет следующим образом:

```yml
info:
  namespace: cigarettes
items:
  classic_cigarette:
    name: Классическая сигарета
    nbt: '{components:{"minecraft:custom_data": {"PublicBukkitValues": {"cigarettes:cigarette": "classic_cigarette"}}}}'
    material: stick
    item_model: cigarettes:classic_cigarette
    max_stack_size: 64
```

В этом примере:

* `namespace: cigarettes` — namespace ItemsAdder;
* `classic_cigarette` — идентификатор предмета в ItemsAdder;
* `material: stick` — базовый материал Minecraft;
* `item_model: cigarettes:classic_cigarette` — модель предмета;
* `max_stack_size: 64` — максимальный размер стака.

Самая важная часть здесь — `nbt`:

```yml
nbt: '{components:{"minecraft:custom_data": {"PublicBukkitValues": {"cigarettes:cigarette": "classic_cigarette"}}}}'
```

### Зачем нужен `nbt`?

Эта строка добавляет в предмет компонент `custom_data`, благодаря которому Cigarettes может определить, что предмет является предметом самого плагина.

В данном случае: `cigarettes:cigarette` — это ключ, по которому Cigarettes распознаёт предмет, а classic_cigarette — идентификатор сигареты, указанной в конфигурации Cigarettes.

Поэтому если в Cigarettes у вас создана сигарета:

```yml
cigarettes:
  classic_cigarette:
    ...
```

то в ItemsAdder необходимо указать:

```yml
"cigarettes:cigarette": "classic_cigarette"
```

Если вы создаёте другую сигарету, значение необходимо изменить:

```yml
"cigarettes:cigarette": "my_cigarette"
```

где `my_cigarette` — идентификатор соответствующей сигареты в конфигурации Cigarettes.

## Настройки предмета

При создании предмета в ItemsAdder рекомендуется указывать те же основные параметры, которые используются для этого предмета в Cigarettes, такие как:

* материал (material);
* название (name);
* описание (lore);
* модель (item_model или custom_model_data);
* максимальный размер стака (max_stack_size);
* настройку кастомного предмета consumable, если она у него включена.

### Активация и использование предмета

Для активной версии сигареты, вейпа или другого кастомного предмета Cigarettes будет использовать настройки, указанные в конфигурации Cigarettes.

То есть ItemsAdder в данном случае отвечает прежде всего за создание предмета и его использование в крафте, а логика Cigarettes продолжает управляться самим плагином.
