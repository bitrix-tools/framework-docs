---
title: Проверить номер телефона UserPhoneAuthTable::validatePhoneNumber
description: Метод UserPhoneAuthTable::validatePhoneNumber проверяет номер телефона по правилам нумерации страны и возвращает true или текст ошибки. ORM вызывает его как валидатор поля PHONE_NUMBER.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserPhoneAuthTable::validatePhoneNumber` разбирает номер методом [Parser::parse](../phone-number/parser/parse.md) и проверяет результат методом [PhoneNumber::isValid](../phone-number/phone-number/is-valid.md).

Карта полей указывает метод среди валидаторов поля `PHONE_NUMBER`, и ORM вызывает его сама при записи через `add` и `update`. Метод `CUser::CheckFields` тоже проверяет номер этим валидатором, когда в данных пользователя есть непустой ключ `PHONE_NUMBER`. Перед проверкой `CUser::CheckFields` приводит номер к формату E.164.

Сигнатура метода в классе `Bitrix\Main\UserPhoneAuthTable`:

```php
public static function validatePhoneNumber($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает номер телефона, например `+44 20 0000 0000` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true`, если номер прошел проверку. Иначе метод возвращает строку с текстом ошибки «Указан некорректный номер телефона.» на языке сайта.

ORM записывает строку в ошибку поля с кодом `BX_INVALID_VALUE`.

## Особенности

- Метод не передает страну в `Parser::parse`. Для номера без кода страны метод берет страну, которую возвращает метод [Parser::getDefaultCountry](../phone-number/parser/get-default-country.md). Эту страну задает параметр `phone_number_default_country` главного модуля. Например, номер `020 0000 0000` проходит проверку, если страна по умолчанию — `GB`, и не проходит, если `RU`.
- Метод не проверяет, что номер свободен. Это делает другой валидатор поля `PHONE_NUMBER`. Подробнее — в разделе [Как класс обрабатывает номер](index.md#phone-processing).
- ORM передает валидатору еще первичный ключ, данные записи и объект поля. Метод использует только первый аргумент.

## Примеры

**Пример.** Код проверяет два номера:

```php
<?php
use Bitrix\Main\UserPhoneAuthTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['+44 20 0000 0000', '12345'] as $number)
{
    $result = UserPhoneAuthTable::validatePhoneNumber($number);

    echo $number . ' — ' . ($result === true ? 'valid' : $result) . PHP_EOL;
}
```

Код выведет:

```text
+44 20 0000 0000 — valid
12345 — Указан некорректный номер телефона.
```

## Смотрите также

- [UserPhoneAuthTable::normalizePhoneNumber](normalize-phone-number.md)
- [Parser::parse](../phone-number/parser/parse.md)
- [PhoneNumber::isValid](../phone-number/phone-number/is-valid.md)
