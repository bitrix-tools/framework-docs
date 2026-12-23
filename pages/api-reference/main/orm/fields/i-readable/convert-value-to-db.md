---
title: Получить значение в виде фрагмента SQL IReadable::convertValueToDb
description: Метод IReadable::convertValueToDb возвращает значение поля в виде фрагмента SQL. Строковое поле отдает экранированное значение в кавычках, числовое — число без кавычек.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IReadable::convertValueToDb` возвращает значение в виде фрагмента SQL. Строковое поле отдает экранированное значение в кавычках, числовое поле — число без кавычек. Фильтр и сохранение подставляют этот фрагмент в запрос.

Сигнатура метода в интерфейсе `Bitrix\Main\ORM\Fields\IReadable`:

```php
public function convertValueToDb($value);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Значение, которое нужно превратить в фрагмент SQL |

Сигнатура PHP не объявляет тип `value`.

## Возвращаемое значение

Докблок объявляет `string`. Конкретный тип задает реализация. Метод `StringField::convertValueToDb` возвращает строку в кавычках, метод `IntegerField::convertValueToDb` — число.

## Особенности

Метод нестатический. Реализации получают SQL-помощник через `$this->getConnection()`.

Значение `SqlExpression` методы `IntegerField::convertValueToDb` и `StringField::convertValueToDb` возвращают без изменений, чтобы выражение попало в запрос как есть.

Если значение равно `null` и поле допускает `null`, методы `IntegerField::convertValueToDb` и `StringField::convertValueToDb` возвращают `null`.

Метод вызывается из `Query\Filter\ConditionTree::convertValue`, когда фильтр собирает SQL для значения, из `SqlHelper::convertToDb` и из `EntityObject::sysSetValue`, когда объект ORM сравнивает новое значение с сохраненным.

## Примеры

**Пример.** Код получает фрагмент SQL для строки с апострофом:

```php
<?php
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = UserTable::getEntity()->getField('NAME');

echo $field->convertValueToDb("O'Reilly");
```

Код выведет `'O\'Reilly'`. Метод экранирует апостроф и берет значение в кавычки.

## Смотрите также

- [ExpressionField::convertValueToDb](../expression-field/convert-value-to-db.md)
- [IReadable::convertValueFromDb](convert-value-from-db.md)
