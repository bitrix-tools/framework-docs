---
title: Получить идентификатор объекта Result::getEntityId
description: Метод Result::getEntityId возвращает идентификатор объекта из результата доставки или null, если объект не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::getEntityId` возвращает идентификатор объекта, к которому относится письмо. Обработчик получает по нему запись своего модуля и меняет ее статус.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function getEntityId()
```

## Возвращаемое значение

Метод возвращает значение свойства `entityId`, которое записал [setEntityId](set-entity-id.md). До первого вызова сеттера свойство не заполнено, и метод возвращает `null`.

## Примеры

**Пример.** Код проверяет идентификатор у нового результата, затем задает его и выводит значение:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
var_dump($result->getEntityId());

$result->setEntityId('42');
echo $result->getEntityId() . PHP_EOL;
```

Код выведет:

```text
NULL
42
```

## Смотрите также

- [setEntityId](set-entity-id.md)
- [isBelongTo](is-belong-to.md)
