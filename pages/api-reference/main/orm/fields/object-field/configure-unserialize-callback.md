---
title: Задать функцию декодирования ObjectField::configureUnserializeCallback
description: Метод ObjectField::configureUnserializeCallback задает функцию, которая восстанавливает объект поля из строки при выборке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ObjectField::configureUnserializeCallback` задает функцию, которая восстанавливает значение поля из строки при выборке. Функцию вызывает метод [decode](decode.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ObjectField`:

```php
public function configureUnserializeCallback($callback)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Функция, которая получает строку из базы данных и возвращает значение поля |

Сигнатура PHP не объявляет тип `callback`.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжать цепочкой.

## Особенности

- Метод только запоминает функцию и не проверяет, что передан callable.
- Пока функцию не задали, [decode](decode.md) вызывает `null` и PHP выбрасывает `Error` с текстом `Value of type null is not callable`.

## Примеры

**Пример.** Код задает восстановление объекта даты и получает объект из строки:

```php
<?php
use Bitrix\Main\ORM\Fields\ObjectField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field =
    (new ObjectField('DEMO_DATE'))
        ->configureUnserializeCallback(fn($value) => new DateTime($value))
;

$date = $field->decode('2026-01-02T03:04:05+00:00');

echo get_class($date), ' ', $date->format('Y-m-d');
```

Код выведет `DateTime 2026-01-02`.

## Смотрите также

- [ObjectField::configureSerializeCallback](configure-serialize-callback.md)
- [ObjectField::decode](decode.md)
