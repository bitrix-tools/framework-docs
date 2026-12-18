---
title: Grid\GridResponse — ответ грида на действие
description: Интерфейс Bitrix\Main\Grid\GridResponse описывает ответ грида после обработки действия — проверку, есть ли что отправить, и отправку клиенту.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `GridResponse` описывает ответ грида после того, как действие грида, панели или строки обработало запрос. Методы ответа проверяют, есть ли что отправить, и отправляют ответ клиенту.

Действия возвращают объект [Result](../../result/index.md). Методы `processRequest` грида, [панели](../panel/panel/process-request.md) и [строк](../row/rows/process-request.md) создают из него ответ фабрикой [GridResponseFactory](../ui/response/grid-response-factory/index.md). Метод [Grid::processRequest](../grid/process-request.md) получает ответ и отправляет его, если метод [isSendable](is-sendable.md) вернул `true`:

```php
if ($response->isSendable())
{
    $response->send();
}
```

Ядро реализует интерфейс в одном классе — `Bitrix\Main\Grid\UI\GridResponse` для компонента `main.ui.grid`. Страницы методов описывают поведение этой реализации.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [isSendable](is-sendable.md) | Проверяет, есть ли в ответе сообщения или данные | |
| [send](send.md) | Отправляет ответ клиенту в JSON и завершает скрипт | |

## Реализация UI\GridResponse {#implementation}

Класс `Bitrix\Main\Grid\UI\GridResponse` хранит сообщения для пользователя и данные. Обычно объект создает фабрика [GridResponseFactory](../ui/response/grid-response-factory/index.md). Фабрика превращает ошибки из `Result` в сообщения, а данные из `Result` — в данные ответа. Объект можно создать и конструктором без аргументов, а затем заполнить методами класса:

- `addMessage(string $message, string $type): void` — добавляет сообщение. В `type` передайте константу класса `Bitrix\Main\Grid\MessageType`, например `MessageType::ERROR`,
- `setPayload(mixed $payload): void` — задает данные ответа.

Метод [send](send.md) отправляет ответ в формате JSON с ключами `messages` и `payload`.

{% note warning "" %}

Метод `Grid::processRequest` отправляет ответ, только если ответ — объект класса `UI\GridResponse` или его наследника. Если переопределить защищенный метод `processGridActionsRequest` грида и вернуть из него свою реализацию интерфейса `GridResponse`, грид не отправит ответ и перейдет к действиям панели. Возвращайте из своего кода объекты `UI\GridResponse`.

{% endnote %}

## Примеры

**Пример.** Код создает ответ из результата действия с ошибкой и проверяет, есть ли что отправить:

```php
<?php
use Bitrix\Main\Error;
use Bitrix\Main\Grid\UI\Response\GridResponseFactory;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
$result->addError(new Error('Unit 5 is locked'));

$response = (new GridResponseFactory())->createFromResult($result);

echo get_class($response) . PHP_EOL;
var_dump($response->isSendable());
```

Код выведет `Bitrix\Main\Grid\UI\GridResponse` и `bool(true)`.

## Смотрите также

- [Grid\GridRequest](../grid-request/index.md)
- [GridResponseFactory](../ui/response/grid-response-factory/index.md)
- [Grid::processRequest](../grid/process-request.md)
- [Грид main.ui.grid](../../../../ui/main-ui-grid.md#server-actions)
