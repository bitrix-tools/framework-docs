---
title: Создать преобразователь для ответа в JSON Converter::toJson
description: Метод Converter::toJson создает объект Converter с форматом OUTPUT_JSON_FORMAT, который переводит ключи массива на всех уровнях в camelCase.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Converter::toJson` создает объект с форматом `OUTPUT_JSON_FORMAT`. Формат переводит ключи массива на всех уровнях вложенности в camelCase с первой строчной буквой, например `SHORT_NAME` в `shortName`. Формат не меняет значения массива.

Контроллер создает такой объект в конструкторе и применяет его в методе [Controller::convertKeysToCamelCase](../../controller/convert-keys-to-camel-case.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Converter`:

```php
public static function toJson()
```

## Возвращаемое значение

Метод возвращает новый объект `Converter`. Формат объекта равен сумме констант `KEYS`, `RECURSIVE`, `TO_CAMEL` и `LC_FIRST`.

## Особенности

Формат переводит каждый ключ в нижний регистр перед тем, как убрать `_`. Ключ, который уже записан в camelCase, теряет заглавные буквы, например `unitId` превращается в `unitid`. Передавайте в метод [process](process.md) данные с ключами в `UPPER_SNAKE` или `snake_case`.

## Примеры

**Пример.** Код переводит ключи списка записей ORM. Числовые ключи списка и значения остаются без изменений, ключ `unitId` теряет заглавную букву:

```php
<?php
use Bitrix\Main\Engine\Response\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$data = Converter::toJson()->process([
    'UNIT_LIST' => [
        ['ID' => 1, 'SHORT_NAME' => 'kg'],
        ['ID' => 2, 'SHORT_NAME' => 'g'],
    ],
    'unitId' => 1,
]);

echo json_encode($data);
```

Код выведет `{"unitList":[{"id":1,"shortName":"kg"},{"id":2,"shortName":"g"}],"unitid":1}`.

## Смотрите также

- [Converter::process](process.md)
- [Controller::convertKeysToCamelCase](../../controller/convert-keys-to-camel-case.md)
