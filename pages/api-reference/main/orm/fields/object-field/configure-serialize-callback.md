---
title: Задать функцию кодирования ObjectField::configureSerializeCallback
description: Метод ObjectField::configureSerializeCallback задает функцию, которая превращает объект поля в строку при сохранении.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ObjectField::configureSerializeCallback` задает функцию, которая превращает значение поля в строку перед записью. Функцию вызывает метод [encode](encode.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ObjectField`:

```php
public function configureSerializeCallback($callback)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Функция, которая получает значение поля и возвращает строку |

Сигнатура PHP не объявляет тип `callback`.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжать цепочкой.

## Особенности

- Метод только запоминает функцию. Проверки, что передан callable, нет.
- Пока функцию не задали, [encode](encode.md) вызывает `null` и PHP выбрасывает `Error` с текстом `Value of type null is not callable`.
- Функция получает значение как есть, без приведения типа.

## Примеры

**Пример.** Код задает кодирование даты и сохраняет объект в виде строки:

```php
<?php
use Bitrix\Main\ORM\Fields\ObjectField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field =
    (new ObjectField('DEMO_DATE'))
        ->configureSerializeCallback(fn($value) => $value->format('Y-m-d'))
;

echo $field->encode(new DateTime('2026-01-02 03:04:05'));
```

Код выведет `2026-01-02`.

## Смотрите также

- [ObjectField::configureUnserializeCallback](configure-unserialize-callback.md)
- [ObjectField::encode](encode.md)
