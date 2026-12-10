---
title: Создать объект IP-адреса IpAddress::__construct
description: Конструктор IpAddress сохраняет строку с IP-адресом без проверки формата.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `IpAddress::__construct` создает объект из строки с IP-адресом в формате IPv4 или IPv6. Если адреса нет, а есть имя хоста, используйте [createByName](create-by-name.md).

Сигнатура метода в классе `Bitrix\Main\Web\IpAddress`:

```php
public function __construct($ip)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ip\* | `string` | Задает IP-адрес, например `192.168.1.10` или `2001:db8::1` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Особенности

- Конструктор сохраняет строку как есть и не проверяет формат. Объект создастся и из строки `example.com`. Проверить адрес можно методами [isIPv4](is-ipv4.md) и [isPrivate](is-private.md), для некорректной строки `isPrivate` вернет `true`.
- Метод [get](get.md) объявляет тип результата `string`. Число он приведет к строке, а для `null`, массива или объекта без `__toString` вызов `get` завершится ошибкой `\TypeError`.

## Примеры

**Пример.** Код создает объект и проверяет адрес:

```php
<?php
use Bitrix\Main\Web\IpAddress;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$ip = new IpAddress('192.168.1.10');

echo $ip->get() . ' ' . var_export($ip->isPrivate(), true);
```

Код выведет `192.168.1.10 true`.

## Смотрите также

- [IpAddress::createByName](create-by-name.md)
- [IpAddress::isPrivate](is-private.md)
