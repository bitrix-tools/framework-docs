---
title: Получить ошибки EventResult::getErrors
description: Метод ORM\EventResult::getErrors возвращает массив ошибок, которые обработчик события ORM добавил в результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventResult::getErrors` возвращает ошибки, которые обработчик добавил методами [addError](add-error.md) и [setErrors](set-errors.md). Метод [Event::getErrors](../event/get-errors.md) вызывает его у каждого результата с типом `ERROR` и переносит ошибки в результат операции.

Сигнатура метода в классе `Bitrix\Main\ORM\EventResult`:

```php
public function getErrors()
```

## Возвращаемое значение

Метод возвращает массив объектов `Bitrix\Main\ORM\EntityError` и [FieldError](../fields/field-error/index.md) в порядке добавления. Если ошибок нет, метод возвращает пустой массив.

## Примеры

**Пример.** Код создает результат, добавляет ошибку и выводит тип результата и тексты ошибок:

```php
<?php
use Bitrix\Main\ORM\EntityError;
use Bitrix\Main\ORM\EventResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new EventResult();
var_dump(count($result->getErrors()));

$result->addError(new EntityError('Unit name is required'));

echo ($result->getType() === EventResult::ERROR ? 'ERROR' : 'SUCCESS') . "\n";
foreach ($result->getErrors() as $error)
{
    echo $error->getMessage() . "\n";
}
```

Код выведет:

```text
int(0)
ERROR
Unit name is required
```

## Смотрите также

- [EventResult::addError](add-error.md)
- [EventResult::setErrors](set-errors.md)
- [Event::getErrors](../event/get-errors.md)
