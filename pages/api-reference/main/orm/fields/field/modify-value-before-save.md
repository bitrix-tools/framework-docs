---
title: Преобразовать значение перед сохранением Field::modifyValueBeforeSave
description: Метод Field::modifyValueBeforeSave прогоняет значение по всем модификаторам сохранения по очереди и возвращает итоговое значение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::modifyValueBeforeSave` прогоняет значение по модификаторам сохранения и возвращает результат.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function modifyValueBeforeSave($value, $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Значение поля |
| data\* | `array` | Строка данных записи, передается каждому модификатору |

Сигнатура PHP не объявляет типы `value` и `data`.

## Возвращаемое значение

Метод возвращает значение после последнего модификатора.

## Особенности

- Каждый модификатор получает значение и строку данных записи.
- Если модификаторов нет, метод возвращает значение без изменений.

## Примеры

**Пример.** Код применяет два модификатора по очереди. Первый переводит значение в верхний регистр, второй дописывает идентификатор из строки данных:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('DEMO_CODE'))
    ->addSaveDataModifier(function ($value, $data) {
        return strtoupper($value);
    })
    ->addSaveDataModifier(function ($value, $data) {
        return $value . '_' . $data['ID'];
    });

echo $field->modifyValueBeforeSave('demo', ['ID' => 7]);
```

Код выведет:

```text
DEMO_7
```

## Смотрите также

- [Field::addSaveDataModifier](add-save-data-modifier.md)
- [Field::getSaveDataModifiers](get-save-data-modifiers.md)
