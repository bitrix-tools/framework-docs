---
title: Восстановить объект из строки ObjectField::decode
description: Метод ObjectField::decode вызывает функцию декодирования поля и возвращает значение, восстановленное из строки базы данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ObjectField::decode` восстанавливает значение поля из строки функцией, которую задает [configureUnserializeCallback](configure-unserialize-callback.md). Конструктор поля подключает метод как модификатор выборки, поэтому ORM вызывает его сама.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ObjectField`:

```php
public function decode($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Значение из базы данных |

Сигнатура PHP не объявляет тип `value`.

## Возвращаемое значение

Метод возвращает результат функции декодирования.

## Особенности

- Если функция декодирования не задана, метод вызывает `null` и PHP выбрасывает `Error` с текстом `Value of type null is not callable`.
- Метод не проверяет, что строка записана тем же форматом: за это отвечает функция декодирования.

## Примеры

**Пример.** Код восстанавливает объект даты из строки:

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

- [ObjectField::encode](encode.md)
- [ObjectField::configureUnserializeCallback](configure-unserialize-callback.md)
