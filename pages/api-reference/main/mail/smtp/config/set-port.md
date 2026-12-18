---
title: Задать порт SMTP-сервера Config::setPort
description: Метод Config::setPort записывает порт SMTP-сервера и приводит значение к целому числу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::setPort` записывает порт SMTP-сервера. Значение приводится к целому числу, поэтому строка `'465'` сохраняется как число `465`.

Сигнатура метода в классе `Bitrix\Main\Mail\Smtp\Config`:

```php
public function setPort($port)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| port\* | `int` | Порт SMTP-сервера. Метод приводит значение к `int` |

## Возвращаемое значение

Метод возвращает этот же объект, поэтому вызов можно ставить в цепочку.

## Особенности

Порт участвует в выборе протокола при проверке и отправке. Порт `465` включает SMTPS, если протокол не задан или задан значением, отличным от `smtp`.

Метод не проверяет диапазон порта и сохраняет любое целое число.

## Примеры

**Пример.** Код передает порт строкой и выводит сохраненное значение:

```php
<?php
use Bitrix\Main\Mail\Smtp\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
$config->setPort('465');

var_dump($config->getPort());
```

Код выведет:

```text
int(465)
```

## Смотрите также

- [getPort](get-port.md)
- [setProtocol](set-protocol.md)
