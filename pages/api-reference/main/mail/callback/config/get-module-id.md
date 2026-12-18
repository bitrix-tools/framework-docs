---
title: Получить идентификатор модуля Config::getModuleId
description: Метод Config::getModuleId возвращает идентификатор модуля из конфигурации обратного вызова или null, если модуль не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getModuleId` возвращает идентификатор модуля, который записан в конфигурации обратного вызова. Если модуль не задавали, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public function getModuleId()
```

## Возвращаемое значение

Метод возвращает значение свойства `moduleId`, которое записал [setModuleId](set-module-id.md). До первого вызова сеттера свойство не заполнено, и метод возвращает `null`.

## Примеры

**Пример.** Код проверяет модуль у новой конфигурации, затем задает его и выводит значение:

```php
<?php
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
var_dump($config->getModuleId());

$config->setModuleId('sender');
echo $config->getModuleId() . PHP_EOL;
```

Код выведет:

```text
NULL
sender
```

## Смотрите также

- [Config::setModuleId](set-module-id.md)
