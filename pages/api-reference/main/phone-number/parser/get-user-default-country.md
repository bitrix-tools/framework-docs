---
title: Получить страну пользователя Parser::getUserDefaultCountry
description: Статический метод Parser::getUserDefaultCountry возвращает страну, которую текущий пользователь последней выбрал в поле ввода телефона.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Parser::getUserDefaultCountry` возвращает страну, которую текущий пользователь выбрал в поле ввода телефона. Поле ввода `BX.PhoneNumber.Input` сохраняет страну в пользовательскую настройку, когда пользователь выбирает флаг страны.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\Parser`:

```php
public static function getUserDefaultCountry()
```

## Возвращаемое значение

Метод возвращает страну, которую текущий пользователь выбрал в поле ввода телефона.

Если страна не задана, метод возвращает пустую строку.

## Примеры

**Пример.** Код берет страну пользователя, а если ее нет — страну по умолчанию из настроек главного модуля. Затем код разбирает номер в национальном формате по этой стране:

```php
<?php
use Bitrix\Main\PhoneNumber\Format;
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$country = Parser::getUserDefaultCountry() ?: Parser::getDefaultCountry();
$number = Parser::getInstance()->parse('020 0000 0000', $country);

echo $country . ' ' . $number->format(Format::E164);
```

Если пользователь не выбирал страну, а в настройках главного модуля выбрана Великобритания, код выведет `GB +442000000000`.

## Смотрите также

- [Parser::getDefaultCountry](get-default-country.md)
- [Parser::parse](parse.md)
