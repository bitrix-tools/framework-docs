---
title: Проверить формат IPv4 IpAddress::isIPv4
description: Метод IpAddress::isIPv4 проверяет, что объект IpAddress хранит корректный адрес IPv4.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IpAddress::isIPv4` проверяет, что объект хранит корректный адрес IPv4. Метод вызывает `filter_var` с фильтром `FILTER_VALIDATE_IP` и флагом `FILTER_FLAG_IPV4`.

Проверьте формат перед вызовом [matchRange](match-range.md), [toUnsigned](to-unsigned.md) и [toRange](to-range.md), они работают только с IPv4.

Сигнатура метода в классе `Bitrix\Main\Web\IpAddress`:

```php
public function isIPv4(): bool
```

## Возвращаемое значение

Метод возвращает `true` для адреса IPv4, например `192.168.1.1`. Для адреса IPv6, в том числе `::ffff:127.0.0.1`, и для произвольной строки метод возвращает `false`.

## Примеры

**Пример.** Код проверяет формат адресов:

```php
<?php
use Bitrix\Main\Web\IpAddress;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['192.168.1.1', '2001:db8::1', '999.1.1.1'] as $address)
{
    echo $address . ' ' . var_export((new IpAddress($address))->isIPv4(), true) . PHP_EOL;
}
```

Код выведет:

```text
192.168.1.1 true
2001:db8::1 false
999.1.1.1 false
```

## Смотрите также

- [IpAddress::isPrivate](is-private.md)
- [IpAddress::matchRange](match-range.md)
