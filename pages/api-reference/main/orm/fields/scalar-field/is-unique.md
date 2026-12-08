---
title: Проверить, отмечено ли поле уникальным ScalarField::isUnique
description: Метод ScalarField::isUnique проверяет, отмечено ли поле уникальным. По этой отметке Entity::createDbTable создает уникальный индекс.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::isUnique` проверяет, отмечено ли поле уникальным. Отметку ставит метод [configureUnique](configure-unique.md) или ключ `unique` в массиве `parameters` конструктора. Метод [Entity::createDbTable](../../entity/create-db-table.md) создает уникальный индекс для каждого поля, у которого `isUnique` возвращает `true`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function isUnique()
```

## Возвращаемое значение

Метод возвращает `true`, если поле отмечено уникальным, и `false`, если нет.

## Примеры

**Пример.** Код ставит полю `CODE` отметку уникальности, проверяет ее, затем снимает и проверяет снова:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('CODE'))->configureUnique();
var_dump($field->isUnique());

$field->configureUnique(false);
var_dump($field->isUnique());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [ScalarField::configureUnique](configure-unique.md)
