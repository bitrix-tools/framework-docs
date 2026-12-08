---
title: Проверить, отмечено ли поле автоинкрементом ScalarField::isAutocomplete
description: Метод ScalarField::isAutocomplete проверяет, отмечено ли поле автоинкрементом, то есть создает ли его значение база данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::isAutocomplete` проверяет, отмечено ли поле автоинкрементом. Отметку ставит метод [configureAutocomplete](configure-autocomplete.md) или ключ `autocomplete` в массиве `parameters` конструктора.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function isAutocomplete()
```

## Возвращаемое значение

Метод возвращает `true`, если значение поля создает база данных, и `false`, если нет.

## Примеры

**Пример.** Код проверяет отметку у поля `ID` с автоинкрементом и у поля `SORT` без него:

```php
<?php
use Bitrix\Main\ORM\Fields\IntegerField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$id = (new IntegerField('ID'))->configurePrimary()->configureAutocomplete();
$sort = new IntegerField('SORT');

var_dump($id->isAutocomplete(), $sort->isAutocomplete());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [ScalarField::configureAutocomplete](configure-autocomplete.md)
- [Entity::getAutoIncrement](../../entity/get-auto-increment.md)
