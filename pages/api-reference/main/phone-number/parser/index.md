---
title: Parser — разбор телефонных номеров
description: Класс Bitrix\Main\PhoneNumber\Parser разбирает строку с телефонным номером в объект PhoneNumber, определяет страну, телефонный код страны, национальный и добавочный номер и проверяет номер.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\PhoneNumber`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Parser` превращает строку с телефонным номером из формы, базы данных или текста в объект [PhoneNumber](../phone-number/index.md). Объект хранит страну, телефонный код страны, национальный номер, добавочный номер и признак валидности. Затем номер выводят в нужном формате методом [PhoneNumber::format](../phone-number/format.md) или классом [Formatter](../formatter/index.md).

У класса один объект, его возвращает метод [getInstance](get-instance.md). Конструктор защищен. Методы, которые работают со страной по умолчанию, статические.

Номер без кода страны метод [parse](parse.md) разбирает по стране из второго аргумента. Если аргумент не передан, метод берет страну по умолчанию из параметра *Страна по умолчанию* на странице *Настройки > Настройки продукта > Настройки модулей > Главный модуль*, вкладка *Почта и СМС*. Если параметр не заполнен, метод определяет страну и записывает ее в этот параметр. Так происходит, даже если номер начинается со знака `+`.

**Пример.** Код разбирает номер в международном формате и выводит его в формате E.164:

```php
<?php
use Bitrix\Main\PhoneNumber\Format;
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+44 20 0000 0000', 'GB');

if ($number->isValid())
{
    echo $number->getCountry() . ' ' . $number->format(Format::E164);
}
```

Код выведет `GB +442000000000`.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getInstance](get-instance.md) | Возвращает единственный объект парсера | |
| [getDefaultCountry](get-default-country.md) | Возвращает страну по умолчанию из настроек главного модуля | |
| [getUserDefaultCountry](get-user-default-country.md) | Возвращает страну, которую текущий пользователь выбрал в поле ввода телефона | |
| [detectCountry](detect-country.md) | Определяет страну по стране регистрации или региону Битрикс24, языку или IP-адресу | |
| [getValidNumberPattern](get-valid-number-pattern.md) | Возвращает регулярное выражение для поиска номеров в тексте | |
| [parse](parse.md) | Разбирает строку в объект `PhoneNumber` | |
| [stripExtension](strip-extension.md) | Отделяет добавочный номер от строки с номером | |

## Смотрите также

- [PhoneNumber](../phone-number/index.md)
- [Formatter](../formatter/index.md)
