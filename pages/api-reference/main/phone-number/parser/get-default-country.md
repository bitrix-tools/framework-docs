---
title: Получить страну по умолчанию Parser::getDefaultCountry
description: Статический метод Parser::getDefaultCountry возвращает двухбуквенный код страны по умолчанию из настроек главного модуля. Если страна не задана, метод определяет ее и сохраняет в настройки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Parser::getDefaultCountry` возвращает двухбуквенный код страны, по которой метод [parse](parse.md) разбирает номера без кода страны. Метод `parse` вызывает его, если страна не передана во втором аргументе.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\Parser`:

```php
public static function getDefaultCountry()
```

## Возвращаемое значение

Метод возвращает двухбуквенный код страны заглавными буквами, например `GB`.

Метод читает параметр `phone_number_default_country` главного модуля. Параметр задают на странице *Настройки > Настройки продукта > Настройки модулей > Главный модуль*, вкладка *Почта и СМС*, поле *Страна по умолчанию*.

Если параметр пуст, метод определяет страну методом [detectCountry](detect-country.md). Если страну определить не удалось, метод возвращает пустую строку.

## Особенности

Если параметр пуст, а метод `detectCountry` вернул известную страну, метод записывает ее идентификатор в параметр `phone_number_default_country`. Следующие вызовы берут страну из параметра и не определяют ее заново.

## Примеры

**Пример.** Код выводит страну по умолчанию:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Parser::getDefaultCountry();
```

Если в настройках главного модуля выбрана Великобритания, код выведет `GB`.

## Смотрите также

- [Parser::detectCountry](detect-country.md)
- [Parser::getUserDefaultCountry](get-user-default-country.md)
- [Parser::parse](parse.md)
