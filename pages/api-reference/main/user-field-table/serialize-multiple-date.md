---
title: Преобразовать даты в строку UserFieldTable::serializeMultipleDate
description: Метод UserFieldTable::serializeMultipleDate преобразует список объектов Date в строку для хранения множественного пользовательского поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldTable::serializeMultipleDate` преобразует список дат в строку. В таком виде хранятся значения множественного пользовательского поля с типом `date`. Метод [unserializeMultipleDate](unserialize-multiple-date.md) восстанавливает список из строки.

Менеджер пользовательских полей и ORM вызывают метод сами, когда сохраняют значения.

Сигнатура метода в классе `Bitrix\Main\UserFieldTable`:

```php
public static function serializeMultipleDate($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `array`, `Traversable` | Задает список объектов [Date](../type/date/index.md). Объекты [DateTime](../type/date-time/index.md) тоже подходят, но метод сохраняет только дату |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку функции PHP `serialize` — массив дат в формате `Y-m-d` с прежними ключами. Константа `MULTIPLE_DATE_FORMAT` задает этот формат. Он не зависит от региональных настроек сайта.

Если `value` — не массив и не `Traversable`, метод возвращает значение без изменений.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Error` | В списке есть не объект, например строка или `null` |

## Примеры

**Пример.** Код преобразует в строку список из даты и даты со временем:

```php
<?php
use Bitrix\Main\Type\Date;
use Bitrix\Main\Type\DateTime;
use Bitrix\Main\UserFieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo UserFieldTable::serializeMultipleDate([
    new Date('2027-03-01', 'Y-m-d'),
    new DateTime('2027-04-01 10:30:15', 'Y-m-d H:i:s'),
]);
```

Код выведет `a:2:{i:0;s:10:"2027-03-01";i:1;s:10:"2027-04-01";}`.

## Смотрите также

- [UserFieldTable::unserializeMultipleDate](unserialize-multiple-date.md)
- [UserFieldTable::serializeMultipleDatetime](serialize-multiple-datetime.md)
