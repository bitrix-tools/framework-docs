---
title: Записать хост обратного вызова Config::setHost
description: Метод Config::setHost записывает хост в конфигурацию обратного вызова и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setHost` записывает хост, который связывают с обратным вызовом. Значение метод сохраняет без проверки.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public function setHost($host)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| host | `string` | Хост, например `example.ru` |

## Возвращаемое значение

Метод возвращает объект `Config`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод не сбрасывает вычисленный идентификатор обратного вызова, в отличие от сеттеров модуля, типа и идентификатора объекта. Хост не входит в идентификатор, который собирает [getId](get-id.md).

## Примеры

**Пример.** Код записывает хост и выводит значение, которое вернул [getHost](get-host.md):

```php
<?php
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = (new Config())
    ->setHost('example.ru');

echo $config->getHost() . PHP_EOL;
```

Код выведет:

```text
example.ru
```

## Смотрите также

- [Config::getHost](get-host.md)
