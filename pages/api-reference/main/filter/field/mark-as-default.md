---
title: Отметить поле по умолчанию Field::markAsDefault
description: Метод Field::markAsDefault включает или выключает у поля флаг по умолчанию. Значение принимает любой тип и сохраняется без приведения к bool.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод включает или выключает флаг поля по умолчанию.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function markAsDefault($isDefault)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| isDefault\* | `bool` | `true` — поле по умолчанию, `false` — обычное поле |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод не проверяет тип аргумента: значение сохраняется как есть. Приводить аргумент к `bool` должен вызывающий код.

Так [TabletDataProvider](../tablet-data-provider/index.md) отмечает поля из списка полей по умолчанию.

## Примеры

**Пример.** Флаг включают и выключают у одного поля:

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
$field = new Field($provider, 'NAME');

$field->markAsDefault(true);
var_dump($field->isDefault());

$field->markAsDefault(false);
var_dump($field->isDefault());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Field](index.md)
- [isDefault](is-default.md)
- [TabletDataProvider](../tablet-data-provider/index.md)
- [toArray](to-array.md)
