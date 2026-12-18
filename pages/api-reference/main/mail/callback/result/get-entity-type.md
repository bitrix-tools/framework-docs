---
title: Получить тип объекта Result::getEntityType
description: Метод Result::getEntityType возвращает тип объекта из результата доставки или null, если тип не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::getEntityType` возвращает тип объекта внутри модуля, к которому относится письмо. Для рассылки модуля `sender` это тип `rcpt`, то есть получатель рассылки.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function getEntityType()
```

## Возвращаемое значение

Метод возвращает значение свойства `entityType`, которое записал [setEntityType](set-entity-type.md). До первого вызова сеттера свойство не заполнено, и метод возвращает `null`.

## Примеры

**Пример.** Код проверяет тип у нового результата, затем задает его и выводит значение:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
var_dump($result->getEntityType());

$result->setEntityType('demo_letter');
echo $result->getEntityType() . PHP_EOL;
```

Код выведет:

```text
NULL
demo_letter
```

## Смотрите также

- [setEntityType](set-entity-type.md)
- [isBelongTo](is-belong-to.md)
