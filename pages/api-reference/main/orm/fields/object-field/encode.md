---
title: Превратить объект в строку ObjectField::encode
description: Метод ObjectField::encode вызывает функцию кодирования поля и возвращает ее результат — строку для записи в базу данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ObjectField::encode` превращает значение поля в строку функцией, которую задает [configureSerializeCallback](configure-serialize-callback.md). Конструктор поля подключает метод как модификатор сохранения, поэтому ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ObjectField`:

```php
public function encode($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Значение поля |

Сигнатура PHP не объявляет тип `value`.

## Возвращаемое значение

Метод возвращает результат функции кодирования.

## Особенности

- Конструктор поля добавляет `encode` первым модификатором сохранения. Поэтому функция кодирования получает исходное значение поля.
- Если функция кодирования не задана, метод вызывает `null` и PHP выбрасывает `Error` с текстом `Value of type null is not callable`.

## Примеры

**Пример.** Код кодирует объект даты строкой в формате ISO 8601:

```php
<?php
use Bitrix\Main\ORM\Fields\ObjectField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field =
    (new ObjectField('DEMO_DATE'))
        ->configureSerializeCallback(fn($value) => $value->format('c'))
;

echo $field->encode(new DateTime('2026-01-02 03:04:05'));
```

Код выведет `2026-01-02T03:04:05+00:00`.

## Смотрите также

- [ObjectField::decode](decode.md)
- [ObjectField::configureSerializeCallback](configure-serialize-callback.md)
