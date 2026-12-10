---
title: Создать объект по имени хоста IpAddress::createByName
description: Статический метод IpAddress::createByName находит адрес IPv4 хоста функцией gethostbyname и создает объект IpAddress.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `IpAddress::createByName` находит IP-адрес хоста функцией PHP `gethostbyname` и создает объект с этим адресом.

Сигнатура метода в классе `Bitrix\Main\Web\IpAddress`:

```php
public static function createByName($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя хоста, например `example.com`. Можно передать и адрес IPv4, тогда объект получит этот адрес |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект `IpAddress`. Если метод вызван у наследника, он вернет объект наследника.

## Особенности

- Функция `gethostbyname` возвращает только адрес IPv4. Для хоста только с адресом IPv6 метод не найдет адрес.
- Если адрес не найден, `gethostbyname` возвращает имя хоста без изменений. Объект тогда хранит имя, а не адрес, и [isPrivate](is-private.md) возвращает `true`. Поэтому проверка `isPrivate` отклонит и хост, которого нет в DNS.
- Для имени хоста метод ищет адрес средствами операционной системы — в файле `hosts`, кеше и на DNS-сервере. Скрипт ждет ответа.

## Примеры

**Пример.** Код находит адрес хоста `localhost` и хоста, которого нет в DNS:

```php
<?php
use Bitrix\Main\Web\IpAddress;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$local = IpAddress::createByName('localhost');
$unknown = IpAddress::createByName('no-such-host.invalid');

echo $local->get() . PHP_EOL;
echo $unknown->get() . ' ' . var_export($unknown->isPrivate(), true);
```

Код выведет `127.0.0.1` и `no-such-host.invalid true`.

## Смотрите также

- [IpAddress::createByUri](create-by-uri.md)
- [IpAddress::isPrivate](is-private.md)
