---
title: Создать ответ об отказе в доступе AjaxJson::createDenied
description: Метод AjaxJson::createDenied создает JSON-ответ со статусом denied, ошибками из коллекции и необязательными данными.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AjaxJson::createDenied` создает ответ со статусом `denied`. Ошибки из коллекции попадают в ключ `errors`, данные — в ключ `data`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\AjaxJson`:

```php
final public static function createDenied(?ErrorCollection $errorCollection = null, $data = null)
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

Ядро само не создает ответ со статусом `denied`. Если контроллер собрал ошибки, ядро возвращает статус `error`, даже когда действие отклонил фильтр проверки прав. Код ответа HTTP в этом случае 401 или 403 — его задает фильтр. Чтобы клиент отличал отказ в доступе от других ошибок, верните ответ `createDenied` из действия.

Статус `denied` не меняет код ответа HTTP. Чтобы ответ `createDenied` из действия пришел, например, с кодом `403 Forbidden`, вызовите [HttpResponse::setStatus](../../../http-response/set-status.md).

## Примеры

**Пример.** Код создает ответ об отказе в доступе и задает код ответа HTTP:

```php
<?php
use Bitrix\Main\Engine\Response\AjaxJson;
use Bitrix\Main\Error;
use Bitrix\Main\ErrorCollection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = AjaxJson::createDenied(new ErrorCollection([
    new Error('Access to units is denied', 'UNIT_ACCESS_DENIED'),
]));
$response->setStatus('403 Forbidden');

echo $response->getContent() . ' ' . $response->getStatus();
```

Код выведет `{"status":"denied","data":null,"errors":[{"message":"Access to units is denied","code":"UNIT_ACCESS_DENIED","customData":null}]} 403`.

## Смотрите также

- [AjaxJson::createError](create-error.md)
- [AjaxJson::getErrorByCode](get-error-by-code.md)
