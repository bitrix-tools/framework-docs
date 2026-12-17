---
title: Получить данные поля Field::getData
description: Метод Field::getData возвращает дополнительные данные поля — массив из ключа data в конструкторе или собранный провайдером в методе assemble.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает дополнительные данные поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function getData()
```

## Возвращаемое значение

Метод возвращает массив данных поля или `null`, если данных нет.

## Особенности

Данные попадают в свойство двумя путями: из ключа `data` в конструкторе и из сборки частичного поля методом [assemble](assemble.md). Для частичного поля сборка заменяет массив целиком — то, что передали в конструкторе, теряется.

Метод возвращает массив как есть, без копии: изменение результата меняет данные поля.

Чтобы прочитать один ключ данных, используют метод [getDataItem](get-data-item.md).

## Примеры

**Пример.** У первого поля данные заданы в конструкторе, у второго их нет:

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

$field = new Field($provider, 'NAME', ['data' => ['items' => ['a' => 'Alpha']]]);
echo json_encode($field->getData(), JSON_UNESCAPED_UNICODE) . PHP_EOL;

$empty = new Field($provider, 'NAME');
var_dump($empty->getData());
```

Код выведет:

```text
{"items":{"a":"Alpha"}}
NULL
```

## Смотрите также

- [Field](index.md)
- [getDataItem](get-data-item.md)
- [assemble](assemble.md)
- [toArray](to-array.md)
