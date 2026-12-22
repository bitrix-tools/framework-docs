---
title: Привести номер телефона к формату E.164 UserPhoneAuthTable::normalizePhoneNumber
description: Метод UserPhoneAuthTable::normalizePhoneNumber приводит номер телефона к формату E.164, например +442000000000. Метод возвращает без изменений номер, который не прошел проверку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserPhoneAuthTable::normalizePhoneNumber` разбирает номер методом [Parser::parse](../phone-number/parser/parse.md) и возвращает его в формате E.164 — знак `+`, код страны и национальный номер без пробелов.

В таком виде класс хранит номера в поле `PHONE_NUMBER`. Обработчики `onBeforeAdd` и `onBeforeUpdate` вызывают метод сами перед записью. Вызывайте метод, чтобы искать запись по номеру, который ввел пользователь. Так делают методы `CUser::SendPhoneCode` и `CUser::VerifyPhoneCode`.

Сигнатура метода в классе `Bitrix\Main\UserPhoneAuthTable`:

```php
public static function normalizePhoneNumber($number, $defaultCountry = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| number\* | `string` | Задает номер телефона, например `+44 20 0000 0000` или `020 0000 0000` |
| defaultCountry | `string` | Задает двухбуквенный код страны для номера без кода страны, например `GB`. По умолчанию — `''`. Тогда метод `Parser::parse` берет страну, которую возвращает метод [Parser::getDefaultCountry](../phone-number/parser/get-default-country.md). Эту страну задает параметр `phone_number_default_country` главного модуля |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает строку — результат метода [PhoneNumber::format](../phone-number/phone-number/format.md) с форматом `Format::E164`:

- для номера, который прошел проверку [PhoneNumber::isValid](../phone-number/phone-number/is-valid.md), — номер в формате E.164, например `+442000000000`,
- для остальных номеров — исходную строку без изменений. Это номера, которые не удалось разобрать или которые не соответствуют правилам нумерации страны.

## Особенности

- Метод не включает добавочный номер в результат. Например, для номера `+44 20 0000 0000#45` метод возвращает `+442000000000`.
- Метод не сообщает, что номер не прошел проверку. Чтобы отличить такой номер, проверьте его методом [validatePhoneNumber](validate-phone-number.md).
- Обработчики `onBeforeAdd` и `onBeforeUpdate` не передают страну. Поэтому для номера без кода страны метод берет страну из `Parser::getDefaultCountry`.

## Примеры

**Пример.** Код приводит к формату E.164 номер с кодом страны, номер с добавочным номером, номер без кода страны и строку `12345`:

```php
<?php
use Bitrix\Main\UserPhoneAuthTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['+44 20 0000 0000', '+44 20 0000 0000#45', '020 0000 0000', '12345'] as $number)
{
    echo $number . ' → ' . UserPhoneAuthTable::normalizePhoneNumber($number, 'GB') . PHP_EOL;
}
```

Код выведет:

```text
+44 20 0000 0000 → +442000000000
+44 20 0000 0000#45 → +442000000000
020 0000 0000 → +442000000000
12345 → 12345
```

Метод не разобрал строку `12345` и вернул ее без изменений.

## Смотрите также

- [UserPhoneAuthTable::validatePhoneNumber](validate-phone-number.md)
- [PhoneNumber::format](../phone-number/phone-number/format.md)
- [Formatter::format](../phone-number/formatter/format.md)
