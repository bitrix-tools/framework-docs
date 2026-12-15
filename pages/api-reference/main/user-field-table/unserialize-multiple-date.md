---
title: Восстановить даты из строки UserFieldTable::unserializeMultipleDate
description: Метод UserFieldTable::unserializeMultipleDate восстанавливает список объектов Date из строки множественного пользовательского поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldTable::unserializeMultipleDate` восстанавливает список дат из строки, которую создал метод [serializeMultipleDate](serialize-multiple-date.md). ORM вызывает метод сама, когда читает множественное пользовательское поле с типом `date`.

Сигнатура метода в классе `Bitrix\Main\UserFieldTable`:

```php
public static function unserializeMultipleDate($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку функции PHP `serialize` с массивом дат |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает массив объектов [Date](../type/date/index.md) с прежними ключами. Для пустой строки и `null` метод возвращает значение без изменений.

Метод разбирает каждую дату в формате `Y-m-d`. Если дата не подходит под этот формат, метод разбирает ее в формате даты из региональных настроек сайта.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ObjectException` | Дата в списке не подходит ни под один из двух форматов |

## Особенности

- Если в списке есть пустая строка или `null`, вместо такого значения метод создает объект с текущей датой.
- Если строка повреждена и PHP не может ее разобрать, метод возвращает `false`. PHP при этом выдает предупреждение.

## Примеры

**Пример.** Код восстанавливает список из строки и выводит даты:

```php
<?php
use Bitrix\Main\UserFieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stored = serialize(['2027-03-01', '2027-04-01']);

foreach (UserFieldTable::unserializeMultipleDate($stored) as $date)
{
    echo get_class($date) . ' ' . $date->format('d.m.Y') . "\n";
}
```

Код выведет:

```text
Bitrix\Main\Type\Date 01.03.2027
Bitrix\Main\Type\Date 01.04.2027
```

## Смотрите также

- [UserFieldTable::serializeMultipleDate](serialize-multiple-date.md)
- [UserFieldTable::unserializeMultipleDatetime](unserialize-multiple-datetime.md)
