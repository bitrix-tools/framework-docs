---
title: Восстановить даты со временем из строки UserFieldTable::unserializeMultipleDatetime
description: Метод UserFieldTable::unserializeMultipleDatetime восстанавливает список объектов DateTime из строки множественного пользовательского поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldTable::unserializeMultipleDatetime` восстанавливает список дат со временем из строки, которую создал метод [serializeMultipleDatetime](serialize-multiple-datetime.md). ORM вызывает метод сама, когда читает множественное пользовательское поле с типом `datetime`.

Сигнатура метода в классе `Bitrix\Main\UserFieldTable`:

```php
public static function unserializeMultipleDatetime($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку функции PHP `serialize` с массивом дат |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает массив объектов [DateTime](../type/date-time/index.md) с прежними ключами. Для пустой строки и `null` метод возвращает значение без изменений.

Метод разбирает каждую дату в формате `Y-m-d H:i:s`. Если дата не подходит под этот формат, метод разбирает ее в формате даты и времени из региональных настроек сайта.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ObjectException` | Дата в списке не подходит ни под один из двух форматов |

## Особенности

- Если в списке есть пустая строка или `null`, вместо такого значения метод создает объект с текущими датой и временем.
- Если строка повреждена и PHP не может ее разобрать, метод возвращает `false`. PHP при этом выдает предупреждение.
- Метод создает объекты в часовом поясе сервера.

## Примеры

**Пример.** Код восстанавливает список из строки и выводит даты:

```php
<?php
use Bitrix\Main\UserFieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$stored = serialize(['2027-03-01 09:00:00', '2027-04-01 10:30:15']);

foreach (UserFieldTable::unserializeMultipleDatetime($stored) as $dateTime)
{
    echo get_class($dateTime) . ' ' . $dateTime->format('d.m.Y H:i:s') . "\n";
}
```

Код выведет:

```text
Bitrix\Main\Type\DateTime 01.03.2027 09:00:00
Bitrix\Main\Type\DateTime 01.04.2027 10:30:15
```

## Смотрите также

- [UserFieldTable::serializeMultipleDatetime](serialize-multiple-datetime.md)
- [UserFieldTable::unserializeMultipleDate](unserialize-multiple-date.md)
