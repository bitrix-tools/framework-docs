---
title: Получить тип объекта Config::getEntityType
description: Метод Config::getEntityType возвращает тип объекта из конфигурации обратного вызова или null, если тип не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getEntityType` возвращает тип объекта, который записан в конфигурации обратного вызова. Тип уточняет, к чему относится письмо внутри модуля.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public function getEntityType()
```

## Возвращаемое значение

Метод возвращает значение свойства `entityType`, которое записал [setEntityType](set-entity-type.md). До первого вызова сеттера свойство не заполнено, и метод возвращает `null`.

## Примеры

**Пример.** Код проверяет тип у новой конфигурации, затем задает его и выводит значение:

```php
<?php
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
var_dump($config->getEntityType());

$config->setEntityType('demo_letter');
echo $config->getEntityType() . PHP_EOL;
```

Код выведет:

```text
NULL
demo_letter
```

## Смотрите также

- [Config::setEntityType](set-entity-type.md)
