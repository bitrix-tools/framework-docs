---
title: Проверить, отмечено ли поле как поле с двоичными данными ScalarField::isBinary
description: Метод ScalarField::isBinary проверяет, отмечено ли поле как поле с двоичными данными.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::isBinary` проверяет, отмечено ли поле как поле с двоичными данными. Отметку ставит метод [configureBinary](configure-binary.md) или ключ `binary` в массиве `parameters` конструктора.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function isBinary()
```

## Возвращаемое значение

Метод возвращает `true`, если поле отмечено, и `false`, если нет. По умолчанию — `false`.

## Примеры

**Пример.** Код проверяет отметку у поля без настройки и у поля с `configureBinary`:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$name = new StringField('NAME');
$hash = (new StringField('HASH'))->configureBinary();

var_dump($name->isBinary(), $hash->isBinary());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [ScalarField::configureBinary](configure-binary.md)
