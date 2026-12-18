---
title: Получить идентификатор модуля Result::getModuleId
description: Метод Result::getModuleId возвращает идентификатор модуля из результата доставки или null, если модуль не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::getModuleId` возвращает идентификатор модуля, которому принадлежит письмо. Это значение контроллер восстанавливает из обратного адреса письма.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function getModuleId()
```

## Возвращаемое значение

Метод возвращает значение свойства `moduleId`, которое записал [setModuleId](set-module-id.md). До первого вызова сеттера свойство не заполнено, и метод возвращает `null`.

## Особенности

Метод не приводит значение к строке: он возвращает ровно то, что записал сеттер.

## Примеры

**Пример.** Код проверяет модуль у нового результата, затем задает его и выводит значение:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
var_dump($result->getModuleId());

$result->setModuleId('sender');
echo $result->getModuleId() . PHP_EOL;
```

Код выведет:

```text
NULL
sender
```

## Смотрите также

- [setModuleId](set-module-id.md)
- [isBelongTo](is-belong-to.md)
