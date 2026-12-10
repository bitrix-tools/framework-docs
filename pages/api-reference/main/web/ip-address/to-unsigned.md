---
title: Получить адрес числом IpAddress::toUnsigned
description: Метод IpAddress::toUnsigned переводит адрес IPv4 в беззнаковое целое число и возвращает его строкой.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IpAddress::toUnsigned` переводит адрес IPv4 в беззнаковое целое число функциями `ip2long` и `sprintf('%u', ...)`. Число удобно хранить в базе данных и сравнивать с границами диапазона.

Сигнатура метода в классе `Bitrix\Main\Web\IpAddress`:

```php
public function toUnsigned(): string
```

## Возвращаемое значение

Метод возвращает число строкой, от `0` до `4294967295`. Например, для `192.168.1.1` — `3232235777`.

## Особенности

- Для адреса IPv6 и некорректной строки `ip2long` возвращает `false`, и метод возвращает `0`. Тот же результат дает адрес `0.0.0.0`. Проверьте формат методом [isIPv4](is-ipv4.md) до вызова.
- Метод возвращает строку, чтобы результат не зависел от разрядности PHP.

## Примеры

**Пример.** Код проверяет, что адрес входит в диапазон, заданный первым и последним адресом:

```php
<?php
use Bitrix\Main\Web\IpAddress;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$ip = (new IpAddress('192.168.1.1'))->toUnsigned();
$from = (new IpAddress('192.168.0.0'))->toUnsigned();
$to = (new IpAddress('192.168.255.255'))->toUnsigned();

echo $ip . ' ' . var_export($ip >= $from && $ip <= $to, true);
```

Код выведет `3232235777 true`. PHP сравнивает числовые строки как числа.

## Смотрите также

- [IpAddress::toRange](to-range.md)
- [IpAddress::isIPv4](is-ipv4.md)
