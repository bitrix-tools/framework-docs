---
title: Установить тип поля Field::setType
description: Метод Field::setType меняет тип поля. Значение не приводится к строке, а в массив поля ключ type попадает, если значение не равно пустой строке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод устанавливает тип поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function setType($type)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| type\* | `string` | Новый тип поля |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод сохраняет значение как есть. Чтобы ключ `type` не попал в массив поля, типу нужно присвоить пустую строку `''`.

## Примеры

**Пример.** Тип поля заменен с `string` на `number`:

```php
<?php
use Bitrix\Main\Filter\Field;
use Bitrix\Main\Filter\Settings;
use Bitrix\Main\Filter\TabletDataProvider;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$provider = new TabletDataProvider(
    new Settings(['ID' => 'field_demo']),
    UserTable::getEntity(),
    ['ID', 'NAME']
);
$field = new Field($provider, 'WEIGHT', ['type' => 'string']);

$field->setType('number');
echo $field->getType() . PHP_EOL;
```

Код выведет:

```text
number
```

## Смотрите также

- [Field](index.md)
- [getType](get-type.md)
- [setSubtype](set-subtype.md)
- [toArray](to-array.md)
