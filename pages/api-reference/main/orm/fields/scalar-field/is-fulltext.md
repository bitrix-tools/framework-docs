---
title: Проверить, отмечено ли поле для полнотекстового поиска ScalarField::isFulltext
description: Метод ScalarField::isFulltext проверяет, отмечено ли поле для полнотекстового поиска.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::isFulltext` проверяет, отмечено ли поле для полнотекстового поиска. Отметку ставит метод [configureFulltext](configure-fulltext.md) или ключ `fulltext` в массиве `parameters` конструктора.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function isFulltext()
```

## Возвращаемое значение

Метод возвращает `true`, если поле отмечено, и `false`, если нет. По умолчанию — `false`.

## Примеры

**Пример.** Код проверяет отметку у поля `DESCRIPTION` до и после вызова `configureFulltext`:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('DESCRIPTION');
var_dump($field->isFulltext());

$field->configureFulltext();
var_dump($field->isFulltext());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [ScalarField::configureFulltext](configure-fulltext.md)
