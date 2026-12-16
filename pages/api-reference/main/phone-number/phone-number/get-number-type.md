---
title: Получить тип номера PhoneNumber::getNumberType
description: Метод PhoneNumber::getNumberType возвращает тип номера, например fixedLine или mobile, который определил метод Parser::parse.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::getNumberType` возвращает тип номера — стационарный, мобильный, бесплатный и другие. Тип определяет метод [Parser::parse](../parser/parse.md) по правилам нумерации страны.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function getNumberType()
```

## Возвращаемое значение

Для валидного номера метод возвращает строку из таблицы [Типы номеров](#types).

Если номер подходит под общий шаблон номеров страны, но не подходит ни под один тип, метод возвращает `false`, а номер невалиден. Если номер не прошел проверку по общему шаблону номеров страны или разбор остановился раньше, метод возвращает `null`. Причины остановки разбора — на странице [Parser::parse](../parser/parse.md).

## Типы номеров {#types}

Для валидного номера метод возвращает одно из значений:

| Значение | Тип номера |
| --- | --- |
| `noInternationalDialling` | Номер, на который нельзя позвонить из другой страны |
| `fixedLine` | Стационарный номер |
| `mobile` | Мобильный номер |
| `pager` | Номер пейджера |
| `tollFree` | Бесплатный для звонящего номер |
| `premiumRate` | Номер с повышенной оплатой звонка |
| `sharedCost` | Номер, звонок на который оплачивают звонящий и владелец вместе |
| `personalNumber` | Персональный номер, который переадресует звонки на другие номера владельца |
| `voip` | Номер IP-телефонии |
| `uan` | Единый номер доступа организации |
| `voicemail` | Номер голосовой почты |

Если правила страны не различают стационарные и мобильные номера, как у США, метод возвращает `fixedLine` и для мобильного номера.

## Примеры

**Пример.** Код выводит тип британского стационарного номера:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('+44 20 0000 0000', 'GB');

echo $number->getNumberType();
```

Код выведет `fixedLine`.

## Смотрите также

- [PhoneNumber::isValid](is-valid.md)
- [PhoneNumber::setNumberType](set-number-type.md)
