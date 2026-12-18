---
title: Задать хост SMTP-сервера Config::setHost
description: Метод Config::setHost записывает адрес SMTP-сервера и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setHost` записывает адрес SMTP-сервера, к которому подключаются при отправке письма или проверке.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function setHost($host)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| host\* | `string` | Доменное имя или IP-адрес SMTP-сервера. Метод сохраняет значение как передали |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Метод не проверяет адрес сервера. Хост проверяют методы [check](check.md) и [checkAuthOutcome](check-auth-outcome.md), когда подключаются к серверу.

В облаке проверка отклоняет хост, который разрешается в частный IP-адрес.

## Примеры

**Пример.** Код записывает хост и проверяет, что метод вернул тот же объект:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
$result = $config->setHost('smtp.example.ru');

var_dump($result === $config);
echo $config->getHost(), PHP_EOL;
```

Код выведет:

```text
bool(true)
smtp.example.ru
```

## Смотрите также

- [getHost](get-host.md)
- [__construct](construct.md)
