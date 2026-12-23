---
title: Преобразовать значение из базы ObjectField::convertValueFromDb
description: Метод ObjectField::convertValueFromDb преобразует значение поля из базы данных в значение PHP через SQL-помощник соединения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ObjectField::convertValueFromDb` преобразует значение из базы данных в значение PHP. Метод вызывает SQL-помощник соединения.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ObjectField`:

```php
public function convertValueFromDb($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Значение из базы данных |

Сигнатура PHP не объявляет тип `value`.

## Возвращаемое значение

Метод возвращает результат метода `convertFromDbString` SQL-помощника соединения.

## Особенности

- Метод работает на уровне чтения строки: он вызывается до модификатора [decode](decode.md), поэтому функция декодирования получает уже преобразованную строку.
- Соединение метод берет так: у сущности поля, затем у самого поля, а если ни того ни другого нет — у приложения. Поэтому метод работает и у поля, которое еще не добавлено в сущность.

## Примеры

**Пример.** Код преобразует строку из базы данных полем демо-сущности:

```php
<?php
use Bitrix\Main\ORM\Fields\ObjectField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new ObjectField('DEMO_DATA'))->configureObjectClass(DateTime::class);

echo $field->convertValueFromDb('2026-01-02');
```

Код выведет `2026-01-02`.

## Смотрите также

- [ObjectField::convertValueToDb](convert-value-to-db.md)
- [IReadable::convertValueFromDb](../i-readable/convert-value-from-db.md)
