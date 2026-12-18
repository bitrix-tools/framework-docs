---
title: Получить хост обратного вызова Config::getHost
description: Метод Config::getHost возвращает хост из конфигурации обратного вызова или null, если хост не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getHost` возвращает хост, который записан в конфигурации обратного вызова. Если хост не задавали, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public function getHost()
```

## Возвращаемое значение

Метод возвращает значение свойства `host`, которое записал [setHost](set-host.md). До первого вызова сеттера свойство не заполнено, и метод возвращает `null`.

## Примеры

**Пример.** Код проверяет хост у новой конфигурации, затем задает его и выводит значение:

```php
<?php
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
var_dump($config->getHost());

$config->setHost('example.ru');
echo $config->getHost() . PHP_EOL;
```

Код выведет:

```text
NULL
example.ru
```

## Смотрите также

- [Config::setHost](set-host.md)
