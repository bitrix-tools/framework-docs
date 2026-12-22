---
title: Получить наибольший размер пакета Connection::getMaxAllowedPacket
description: Метод Connection::getMaxAllowedPacket возвращает наибольший размер пакета в байтах для обмена с сервером. Базовый класс возвращает PHP_INT_MAX. Соединение с MySQL читает переменную max_allowed_packet.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Connection::getMaxAllowedPacket` возвращает наибольший размер пакета в байтах, который можно отправить серверу или получить от него. По этому значению код может решить, сколько строк поместится в один запрос.

Сигнатура метода в классе `Bitrix\Main\Data\Connection`:

```php
public function getMaxAllowedPacket()
```

## Возвращаемое значение

Метод возвращает целое число. Значение зависит от класса соединения:

| Класс соединения | Значение |
| --- | --- |
| `Connection` и наследники, которые не переопределяют метод, в том числе [PgsqlConnection](../../db/pgsql-connection/index.md) | `PHP_INT_MAX` — ограничения нет |
| [MysqliConnection](../../db/mysqli-connection/index.md) | Значение переменной сервера `max_allowed_packet`. Если переменную прочитать не удалось — `0` |

## Особенности

Соединение с MySQL выполняет запрос `SHOW VARIABLES LIKE 'max_allowed_packet'` при первом вызове и запоминает значение до конца работы скрипта. Значение общее для всех объектов соединений с MySQL. Если сайт работает с несколькими серверами MySQL, метод у каждого соединения вернет значение того сервера, к которому код обратился первым.

## Примеры

**Пример.** Код получает наибольший размер пакета у соединения по умолчанию и проверяет, что значение больше нуля:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$maxPacket = Application::getConnection()->getMaxAllowedPacket();

var_dump(is_int($maxPacket) && $maxPacket > 0);
```

Код выведет `bool(true)`.

## Смотрите также

- [DB\Connection](../../db/connection/index.md)
- [MysqliConnection](../../db/mysqli-connection/index.md)
