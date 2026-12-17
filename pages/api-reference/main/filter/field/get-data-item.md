---
title: Получить элемент данных поля Field::getDataItem
description: Метод Field::getDataItem возвращает один ключ из данных поля. Если ключа нет или значение равно null, метод возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает один элемент данных поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function getDataItem($key)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Ключ в массиве данных поля |

## Возвращаемое значение

Метод возвращает значение по ключу или `null`, если данных у поля нет, ключа в массиве нет или значение по ключу равно `null`.

## Особенности

Метод проверяет наличие ключа через `isset`, поэтому существующий ключ со значением `null` неотличим от отсутствующего: в обоих случаях результат `null`.

Ключ с пустым массивом метод вернет: пустой массив хранится как значение.

## Примеры

**Пример.** В данных поля есть ключ `items` и ключ `hint` со значением `null`. Код читает оба ключа и ключ, которого нет:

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
$field = new Field($provider, 'WEIGHT', [
    'data' => [
        'items' => ['1' => 'kilogram'],
        'hint' => null,
    ],
]);

echo json_encode($field->getDataItem('items'), JSON_UNESCAPED_UNICODE) . PHP_EOL;
var_dump($field->getDataItem('hint'));
var_dump($field->getDataItem('missing'));
```

Код выведет:

```text
{"1":"kilogram"}
NULL
NULL
```

## Смотрите также

- [Field](index.md)
- [getData](get-data.md)
- [assemble](assemble.md)
- [toArray](to-array.md)
