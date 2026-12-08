---
title: Создать ответ с ошибкой AjaxJson::createError
description: Метод AjaxJson::createError создает JSON-ответ со статусом error, ошибками из коллекции и необязательными данными.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AjaxJson::createError` создает ответ со статусом `error`. Ошибки из коллекции попадают в ключ `errors`, данные — в ключ `data`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\AjaxJson`:

```php
final public static function createError(?ErrorCollection $errorCollection = null, $data = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| errorCollection | [ErrorCollection](../../../error-collection/index.md), `null` | Задает ошибки ответа. Если передать `null`, ответ получит пустой список `errors`. По умолчанию — `null` |
| data | `mixed` | Задает данные ответа. По умолчанию — `null` |

Тип параметра `data` описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает новый объект `AjaxJson`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Метод [Web\Json::encode](../../../web/json/encode.md) не смог закодировать данные или ошибки, например строку с некорректным UTF-8. Сообщение начинается с `JSON error:` |

## Особенности

Каждая ошибка попадает в ответ объектом с ключами `message`, `code` и `customData`. Набор ключей задает метод [Error::jsonSerialize](../../../error/json-serialize.md).

Ответ хранит ту же коллекцию, которую передали в метод. Методы [getErrors](get-errors.md) и [getErrorByCode](get-error-by-code.md) вернут и ошибку, которую добавили в коллекцию позже, но в тело ответа она не попадет. Метод формирует тело ответа один раз, при создании объекта.

Статус `error` не меняет код ответа HTTP. Чтобы клиент получил, например, `400 Bad Request`, вызовите [HttpResponse::setStatus](../../../http-response/set-status.md).

## Примеры

**Пример 1.** Код создает ответ с двумя ошибками проверки и введенными данными:

```php
<?php
use Bitrix\Main\Engine\Response\AjaxJson;
use Bitrix\Main\Error;
use Bitrix\Main\ErrorCollection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$errors = new ErrorCollection([
    new Error('Unit code is required', 'UNIT_CODE_EMPTY'),
    new Error('Sort must be a number', 'UNIT_SORT_INVALID', ['field' => 'sort']),
]);

$response = AjaxJson::createError($errors, ['sort' => 'abc']);

echo $response->getContent();
```

Код выведет:

```text
{"status":"error","data":{"sort":"abc"},"errors":[{"message":"Unit code is required","code":"UNIT_CODE_EMPTY","customData":null},{"message":"Sort must be a number","code":"UNIT_SORT_INVALID","customData":{"field":"sort"}}]}
```

**Пример 2.** Код добавляет ошибку в коллекцию после создания ответа. Метод `getErrors` видит новую ошибку, а тело ответа — нет:

```php
<?php
use Bitrix\Main\Engine\Response\AjaxJson;
use Bitrix\Main\Error;
use Bitrix\Main\ErrorCollection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$errors = new ErrorCollection();
$response = AjaxJson::createError($errors);

$errors->setError(new Error('Unit code is required', 'UNIT_CODE_EMPTY'));

echo count($response->getErrors()) . ' ' . $response->getContent();
```

Код выведет `1 {"status":"error","data":null,"errors":[]}`. Добавьте ошибки в коллекцию до вызова `createError`.

## Смотрите также

- [AjaxJson::createDenied](create-denied.md)
- [AjaxJson::getErrors](get-errors.md)
- [ErrorCollection](../../../error-collection/index.md)
