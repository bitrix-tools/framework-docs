---
title: Преобразовать значение из базы данных IReadable::convertValueFromDb
description: Метод IReadable::convertValueFromDb превращает значение, которое вернула база данных, в значение PHP. Реализация обращается к SQL-помощнику соединения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IReadable::convertValueFromDb` преобразует значение, которое вернуло соединение, в значение PHP. Приведение задает реализация вместе с SQL-помощником соединения. Поле `DatetimeField` превращает строку в объект даты, поле `IntegerField` возвращает число.

Сигнатура метода в интерфейсе `Bitrix\Main\ORM\Fields\IReadable`:

```php
public function convertValueFromDb($value);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Значение, которое вернула база данных |

Сигнатура PHP не объявляет тип `value`.

## Возвращаемое значение

Метод возвращает значение PHP типа поля. Докблок объявляет `mixed`, конкретный тип задает реализация.

## Особенности

Метод нестатический. Реализации получают SQL-помощник через `$this->getConnection()`. Поле берет соединение своей сущности, а без сущности — соединение по умолчанию приложения.

Метод вызывается из `SqlHelper::convertFromDb`, когда ORM приводит значение колонки к типу поля.

## Примеры

**Пример.** Код преобразует строку даты из базы данных в значение PHP:

```php
<?php
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = UserTable::getEntity()->getField('DATE_REGISTER');

echo get_class($field->convertValueFromDb('2026-11-11 10:00:00'));
```

Код выведет `Bitrix\Main\Type\DateTime`.

## Смотрите также

- [ExpressionField::convertValueFromDb](../expression-field/convert-value-from-db.md)
- [IReadable::convertValueToDb](convert-value-to-db.md)
