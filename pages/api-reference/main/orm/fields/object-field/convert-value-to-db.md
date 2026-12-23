---
title: Преобразовать значение для SQL ObjectField::convertValueToDb
description: Метод ObjectField::convertValueToDb возвращает значение поля в виде фрагмента SQL и сохраняет null у nullable-поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ObjectField::convertValueToDb` возвращает значение поля в виде фрагмента SQL. Метод вызывает SQL-помощник соединения.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ObjectField`:

```php
public function convertValueToDb($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Значение поля |

Сигнатура PHP не объявляет тип `value`.

## Возвращаемое значение

Метод возвращает строку, подготовленную методом `convertToDbString` SQL-помощника. Значение `null` у поля, которое допускает `NULL`, метод возвращает без изменений.

## Особенности

- Метод вызывается после модификатора [encode](encode.md): в SQL попадает уже закодированное значение.
- Значение `null` метод пропускает только у nullable-поля. У обычного поля `null` уходит в SQL-помощник как значение.
- Метод не экранирует значение сам: за экранирование отвечает SQL-помощник соединения.
- Соединение метод берет у сущности поля, затем у самого поля, а если ни того ни другого нет — у приложения.

## Примеры

**Пример.** Код получает значение в виде фрагмента SQL:

```php
<?php
use Bitrix\Main\ORM\Fields\ObjectField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new ObjectField('DEMO_DATA'))->configureObjectClass(DateTime::class);

echo $field->convertValueToDb('demo');
```

Код выведет `'demo'`.

## Смотрите также

- [ObjectField::convertValueFromDb](convert-value-from-db.md)
- [IReadable::convertValueToDb](../i-readable/convert-value-to-db.md)
