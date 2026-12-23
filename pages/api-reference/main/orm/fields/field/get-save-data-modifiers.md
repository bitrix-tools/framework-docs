---
title: Получить модификаторы сохранения Field::getSaveDataModifiers
description: Метод Field::getSaveDataModifiers возвращает список модификаторов значения перед сохранением. При первом вызове метод собирает список из callback параметров и добавленных модификаторов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::getSaveDataModifiers` возвращает список функций, которые преобразуют значение поля перед записью в базу данных. При первом вызове метод собирает список, дальше возвращает готовый.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function getSaveDataModifiers()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает массив callable.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Callback из параметра `save_data_modification` вернул не массив. Текст исключения — `Save Data Modification for … field of … entity should return array of modifiers (callbacks)` |
| `Bitrix\Main\SystemException` | В список попал элемент, который не вызывается как callable. Текст и условие описаны на странице [Field::addSaveDataModifier](add-save-data-modifier.md) |

## Особенности

- Список собирается один раз. Первый вызов сначала вызывает callback из параметра `save_data_modification` и добавляет результат, затем добавляет отложенные элементы из [addSaveDataModifier](add-save-data-modifier.md).
- Модификатор сохранения получает значение и строку данных записи.
- Метод [setSerialized](set-serialized.md) добавляет в этот список функцию `serialize` самого поля.

## Примеры

**Пример.** Код добавляет модификатор сохранения и выводит их число:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('DEMO_CODE'))
    ->addSaveDataModifier(function ($value, $data) {
        return trim($value);
    });

echo count($field->getSaveDataModifiers());
```

Код выведет:

```text
1
```

## Смотрите также

- [Field::addSaveDataModifier](add-save-data-modifier.md)
- [Field::modifyValueBeforeSave](modify-value-before-save.md)
