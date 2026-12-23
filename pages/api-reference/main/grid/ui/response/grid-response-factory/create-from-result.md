---
title: Создать ответ грида из результата GridResponseFactory::createFromResult
description: Метод Grid\UI\Response\GridResponseFactory::createFromResult создает ответ грида UI\GridResponse из объекта Result — ошибки становятся сообщениями, данные — данными ответа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridResponseFactory::createFromResult` создает [ответ грида](../../../grid-response/index.md) из результата действия. Грид, панель и строки вызывают его, когда действие вернуло объект `Result`.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\Response\GridResponseFactory`:

```php
public function createFromResult(Result $result): GridResponse
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| result\* | [Bitrix\Main\Result](../../../../result/index.md) | Задает результат действия с ошибками и данными |

## Возвращаемое значение

Метод возвращает новый объект [Grid\UI\GridResponse](../../grid-response/index.md):

- каждый текст ошибки из [getErrorMessages](../../../../result/get-error-messages.md) становится сообщением с типом `MessageType::ERROR`,
- данные из [getData](../../../../result/get-data.md) становятся данными ответа, если массив непустой.

Если в `Result` нет ни ошибок, ни данных, метод [isSendable](../../../grid-response/is-sendable.md) ответа возвращает `false`.

## Особенности

- Метод не создает сообщения других типов, например `MessageType::SUCCESS`. Чтобы отправить такое сообщение, создайте объект `UI\GridResponse` конструктором и добавьте сообщение методом `addMessage`.
- Сообщение содержит только тип и текст. Код ошибки и ее дополнительные данные в ответ не попадают.

## Примеры

**Пример.** Код создает ответ из результата действия с ошибкой и данными и отправляет ответ. Метод `send` очищает буфер вывода, выводит JSON и завершает скрипт, поэтому вызывайте его последним:

```php
<?php
use Bitrix\Main\Error;
use Bitrix\Main\Grid\UI\Response\GridResponseFactory;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
$result->addError(new Error('Unit 5 is locked', 'DEMO_LOCKED'));
$result->setData(['processed' => [7]]);

$response = (new GridResponseFactory())->createFromResult($result);

if ($response->isSendable())
{
    $response->send();
}
```

Код выведет `{"messages":[{"TYPE":"ERROR","TEXT":"Unit 5 is locked"}],"payload":{"processed":[7]}}`. Код ошибки `DEMO_LOCKED` в ответ не попал.

## Смотрите также

- [GridResponse::send](../../../grid-response/send.md)
- [GridResponse::isSendable](../../../grid-response/is-sendable.md)
- [Result::addError](../../../../result/add-error.md)
