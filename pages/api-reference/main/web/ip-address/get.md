---
title: Получить адрес строкой IpAddress::get
description: Метод IpAddress::get возвращает строку, которую хранит объект IpAddress.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IpAddress::get` возвращает адрес, который хранит объект. Тот же результат дает приведение объекта к строке.

Сигнатура метода в классе `Bitrix\Main\Web\IpAddress`:

```php
public function get(): string
```

## Возвращаемое значение

Метод возвращает строку, переданную в конструктор, или адрес, найденный методами [createByName](create-by-name.md) и [createByUri](create-by-uri.md). Если адрес не найден в DNS, метод возвращает имя хоста.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | В конструктор передан `null`, массив или объект без `__toString` |

## Примеры

**Пример.** Код получает адрес методом и приведением к строке:

```php
<?php
use Bitrix\Main\Web\IpAddress;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$ip = new IpAddress('203.0.113.5');

echo $ip->get() . PHP_EOL;
echo 'Адрес: ' . $ip;
```

Код выведет `203.0.113.5` и `Адрес: 203.0.113.5`.

## Смотрите также

- [IpAddress::__construct](construct.md)
- [IpAddress::createByName](create-by-name.md)
