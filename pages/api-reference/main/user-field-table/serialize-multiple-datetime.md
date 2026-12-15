---
title: Преобразовать даты со временем в строку UserFieldTable::serializeMultipleDatetime
description: Метод UserFieldTable::serializeMultipleDatetime преобразует список объектов DateTime в строку для хранения множественного пользовательского поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldTable::serializeMultipleDatetime` преобразует список дат со временем в строку. В таком виде хранятся значения множественного пользовательского поля с типом `datetime`. Метод [unserializeMultipleDatetime](unserialize-multiple-datetime.md) восстанавливает список из строки.

Менеджер пользовательских полей и ORM вызывают метод сами, когда сохраняют значения.

Сигнатура метода в классе `Bitrix\Main\UserFieldTable`:

```php
public static function serializeMultipleDatetime($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `array`, `Traversable` | Задает список объектов [DateTime](../type/date-time/index.md) |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку функции PHP `serialize` — массив дат в формате `Y-m-d H:i:s` с прежними ключами. Константа `MULTIPLE_DATETIME_FORMAT` задает этот формат. Он не зависит от региональных настроек сайта.

Если `value` — не массив и не `Traversable`, метод возвращает значение без изменений.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Error` | В списке есть не объект, например строка или `null` |

## Особенности

Строка не содержит часовой пояс. Метод берет время в часовом поясе объекта, а [unserializeMultipleDatetime](unserialize-multiple-datetime.md) создает объекты в часовом поясе сервера. Если часовой пояс даты отличается от пояса сервера, после чтения получится другой момент времени.

## Примеры

**Пример.** Код преобразует список из двух дат в строку:

```php
<?php
use Bitrix\Main\Type\DateTime;
use Bitrix\Main\UserFieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo UserFieldTable::serializeMultipleDatetime([
    new DateTime('2027-03-01 09:00:00', 'Y-m-d H:i:s'),
    new DateTime('2027-04-01 10:30:15', 'Y-m-d H:i:s'),
]);
```

Код выведет `a:2:{i:0;s:19:"2027-03-01 09:00:00";i:1;s:19:"2027-04-01 10:30:15";}`.

## Смотрите также

- [UserFieldTable::unserializeMultipleDatetime](unserialize-multiple-datetime.md)
- [UserFieldTable::serializeMultipleDate](serialize-multiple-date.md)
