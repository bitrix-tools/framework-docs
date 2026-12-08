---
title: Задать имя колонки без цепочки ScalarField::setColumnName
description: Метод ScalarField::setColumnName задает имя колонки поля в таблице и ничего не возвращает. Для описания полей в getMap используйте configureColumnName.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::setColumnName` задает имя колонки поля в таблице. Метод работает как [configureColumnName](configure-column-name.md), но не возвращает объект поля, поэтому цепочку после него продолжить нельзя. Для описания полей в `getMap` используйте `configureColumnName`.

Ядро вызывает `setColumnName`, когда меняет имя колонки у копии готового поля.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function setColumnName($column_name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| column_name\* | `string` | Задает имя колонки в таблице. Метод не проверяет значение |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код копирует поле, меняет имя колонки у копии и выводит имена колонок обоих полей:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('NAME');

$copy = clone $field;
$copy->setColumnName('UNIT_NAME');

echo $field->getColumnName() . ' ' . $copy->getColumnName();
```

Код выведет `NAME UNIT_NAME`.

## Смотрите также

- [ScalarField::configureColumnName](configure-column-name.md)
- [ScalarField::getColumnName](get-column-name.md)
