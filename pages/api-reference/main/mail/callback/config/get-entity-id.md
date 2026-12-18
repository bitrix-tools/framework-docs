---
title: Получить идентификатор объекта Config::getEntityId
description: Метод Config::getEntityId возвращает идентификатор объекта из конфигурации обратного вызова или null, если идентификатор не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getEntityId` возвращает идентификатор объекта, к которому относится письмо. Это может быть идентификатор записи в таблице или адрес электронной почты.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Config`:

```php
public function getEntityId()
```

## Возвращаемое значение

Метод возвращает значение свойства `entityId`, которое записал [setEntityId](set-entity-id.md). До первого вызова сеттера свойство не заполнено, и метод возвращает `null`.

## Примеры

**Пример.** Код проверяет идентификатор у новой конфигурации, затем задает его и выводит значение:

```php
<?php
use Bitrix\Main\Mail\Callback\Config;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config();
var_dump($config->getEntityId());

$config->setEntityId('42');
echo $config->getEntityId() . PHP_EOL;
```

Код выведет:

```text
NULL
42
```

## Смотрите также

- [Config::setEntityId](set-entity-id.md)
