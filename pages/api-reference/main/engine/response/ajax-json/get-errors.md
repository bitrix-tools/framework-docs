---
title: Получить ошибки ответа AjaxJson::getErrors
description: Метод AjaxJson::getErrors возвращает массив ошибок из коллекции, которую передали при создании ответа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AjaxJson::getErrors` возвращает ошибки из коллекции, которую передали в конструктор или в методы [createError](create-error.md) и [createDenied](create-denied.md). Метод входит в интерфейс `Bitrix\Main\Errorable`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\AjaxJson`:

```php
final public function getErrors()
```

## Возвращаемое значение

Метод возвращает массив объектов [Error](../../../error/index.md). Если ошибок нет, метод возвращает пустой массив.

## Особенности

Метод читает коллекцию в момент вызова, а тело ответа содержит ошибки на момент создания объекта. Если добавить ошибку в коллекцию после создания ответа, метод ее вернет, а в тело ответа она не попадет.

## Примеры

**Пример.** Код создает ответ с двумя ошибками и выводит коды ошибок:

```php
<?php
use Bitrix\Main\Engine\Response\AjaxJson;
use Bitrix\Main\Error;
use Bitrix\Main\ErrorCollection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = AjaxJson::createError(new ErrorCollection([
    new Error('Unit code is required', 'UNIT_CODE_EMPTY'),
    new Error('Sort must be a number', 'UNIT_SORT_INVALID'),
]));

foreach ($response->getErrors() as $error)
{
    echo $error->getCode() . PHP_EOL;
}
```

Код выведет:

```text
UNIT_CODE_EMPTY
UNIT_SORT_INVALID
```

## Смотрите также

- [AjaxJson::getErrorByCode](get-error-by-code.md)
- [Error](../../../error/index.md)
