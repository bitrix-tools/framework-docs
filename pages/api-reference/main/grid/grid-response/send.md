---
title: Отправить ответ грида GridResponse::send
description: Метод Grid\GridResponse::send отправляет ответ грида клиенту. В UI\GridResponse он очищает буфер вывода, отдает JSON с сообщениями и данными и завершает скрипт.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridResponse::send` отправляет ответ грида клиенту. Метод [Grid::processRequest](../grid/process-request.md) вызывает его, если действие вернуло результат и метод [isSendable](is-sendable.md) ответа вернул `true`.

Сигнатура метода в интерфейсе `Bitrix\Main\Grid\GridResponse`:

```php
public function send(): void;
```

## Возвращаемое значение

В классе `Bitrix\Main\Grid\UI\GridResponse` метод завершает скрипт и не возвращает управление.

## Особенности

В классе `UI\GridResponse` метод выполняет три шага:

1. Очищает буфер вывода методом `$APPLICATION->RestartBuffer()`. Все, что страница вывела до вызова, не попадает в ответ.
2. Создает ответ [Json](../../engine/response/json/index.md) с массивом `['messages' => [...], 'payload' => ...]`. Ключ `messages` есть всегда, даже без сообщений. Каждое сообщение — массив с ключами `TYPE` и `TEXT`. Метод добавляет ключ `payload`, только если данные непустые.
3. Передает ответ в метод [Application::end](../../application/end.md). Ответ уходит с заголовком `Content-Type: application/json; charset=UTF-8`, затем ядро завершает скрипт.

Метод передает в `Application::end` первым аргументом число `200`. Это код завершения скрипта для `exit`, а не код ответа HTTP. Если запустить скрипт из консоли, он завершится с кодом `200`.

Метод не задает код ответа HTTP. Если код задали раньше, например `404`, ответ уйдет с этим кодом.

{% note warning "" %}

Код после вызова `send` не выполняется. Вызывайте метод последним шагом обработки запроса.

{% endnote %}

## Примеры

**Пример.** Код создает ответ с сообщением об ошибке и данными и отправляет его. Код выводит строку `Page content` до вызова, поэтому строка не попадет в ответ. Строка после `send` не выполнится:

```php
<?php
use Bitrix\Main\Grid\MessageType;
use Bitrix\Main\Grid\UI\GridResponse;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo 'Page content';

$response = new GridResponse();
$response->addMessage('Unit 5 is locked', MessageType::ERROR);
$response->setPayload(['count' => 0]);

if ($response->isSendable())
{
    $response->send();
}

echo 'Not printed';
```

Код выведет `{"messages":[{"TYPE":"ERROR","TEXT":"Unit 5 is locked"}],"payload":{"count":0}}`.

## Смотрите также

- [GridResponse::isSendable](is-sendable.md)
- [Application::end](../../application/end.md)
- [Grid::processRequest](../grid/process-request.md)
