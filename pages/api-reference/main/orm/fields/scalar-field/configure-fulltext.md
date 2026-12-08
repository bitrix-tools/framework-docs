---
title: Отметить поле для полнотекстового поиска ScalarField::configureFulltext
description: Метод ScalarField::configureFulltext отмечает поле для полнотекстового поиска. StringField готовит его значение для записи методом SqlHelper::convertToFullText.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::configureFulltext` отмечает поле для полнотекстового поиска. По умолчанию отметки нет.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function configureFulltext($value = true)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | `bool` | Ставит отметку при `true` и снимает при `false`. Метод приводит значение к `bool`. По умолчанию — `true` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Отметку учитывает только `StringField`. Поле готовит значение для записи методом [SqlHelper::convertToFullText](../../../db/sql-helper/convert-to-full-text.md). В MySQL это экранированная строка без обрезки по длине поля. В PostgreSQL поле оборачивает значение в функцию `safe_text_for_tsvector`. Поле `TextField` отметку не учитывает.
- Если поле отмечено и методом [configureBinary](configure-binary.md), действует отметка двоичных данных.
- Метод [Entity::createDbTable](../../entity/create-db-table.md) не создает полнотекстовый индекс.
- Соединение PostgreSQL само ставит отметку полям колонок с полнотекстовым индексом, когда описывает поля существующей таблицы.

## Примеры

**Пример.** Код отмечает поле `DESCRIPTION` и проверяет отметку:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('DESCRIPTION'))->configureFulltext();

var_dump($field->isFulltext());
```

Код выведет `bool(true)`.

## Смотрите также

- [ScalarField::isFulltext](is-fulltext.md)
- [ScalarField::configureBinary](configure-binary.md)
