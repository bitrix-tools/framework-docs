---
title: Отметить поле с двоичными данными ScalarField::configureBinary
description: Метод ScalarField::configureBinary отмечает поле с двоичными данными. StringField передает такое значение в базу данных без обрезки по длине поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::configureBinary` отмечает поле с двоичными данными. По умолчанию отметки нет.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function configureBinary($value = true)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | `bool` | Ставит отметку при `true` и снимает при `false`. Метод приводит значение к `bool`. По умолчанию — `true` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Отметку учитывает только `StringField`. Поле готовит значение для записи методом [SqlHelper::convertToDbBinary](../../../db/sql-helper/convert-to-db-binary.md). В MySQL это экранированная строка без обрезки по длине поля. В PostgreSQL — строка, экранированная функцией `pg_escape_bytea`. Поле `TextField` отметку не учитывает.
- Тип колонки в [Entity::createDbTable](../../entity/create-db-table.md) от отметки не зависит.
- Соединение PostgreSQL само ставит отметку полям колонок `bytea`, когда описывает поля существующей таблицы.

## Примеры

**Пример.** Код отмечает поле `HASH` и проверяет отметку:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('HASH'))->configureBinary();

var_dump($field->isBinary());
```

Код выведет `bool(true)`.

## Смотрите также

- [ScalarField::isBinary](is-binary.md)
- [ScalarField::configureFulltext](configure-fulltext.md)
