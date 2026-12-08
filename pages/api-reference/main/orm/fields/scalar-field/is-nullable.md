---
title: Проверить, отмечено ли поле как допускающее NULL ScalarField::isNullable
description: Метод ScalarField::isNullable проверяет, допускает ли поле значение NULL.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::isNullable` проверяет, допускает ли поле значение `NULL`. Отметку ставит метод [configureNullable](configure-nullable.md) или ключ `nullable` в массиве `parameters` конструктора.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function isNullable()
```

## Возвращаемое значение

Метод возвращает `true`, если поле допускает `NULL`, и `false`, если нет.

## Примеры

**Пример.** Код проверяет поле `NAME` до и после вызова `configureNullable`:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('NAME');
var_dump($field->isNullable());

$field->configureNullable();
var_dump($field->isNullable());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [ScalarField::configureNullable](configure-nullable.md)
- [ScalarField::getGetterTypeHint](get-getter-type-hint.md)
