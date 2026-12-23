---
title: Отправить ответ грида клиенту UI\GridResponse::send
description: 'Метод Grid\UI\GridResponse::send очищает буфер вывода, отдает JSON с сообщениями и данными и завершает скрипт.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `GridResponse::send` отправляет ответ грида клиенту. Метод реализует требование интерфейса [GridResponse](../../grid-response/index.md) и подробно описан на странице [GridResponse::send](../../grid-response/send.md). Метод [Grid::processRequest](../../grid/process-request.md) вызывает его, если действие вернуло результат и метод [isSendable](is-sendable.md) вернул `true`.

Сигнатура метода в классе `Bitrix\Main\Grid\UI\GridResponse`:

```php
public function send(): void
```

## Возвращаемое значение

Метод не возвращает управление. Ядро завершает скрипт внутри вызова, поэтому код после `send` не выполняется.

## Особенности

Метод выполняет четыре шага.

1. Очищает буфер вывода методом `$APPLICATION->RestartBuffer()`. Все, что страница вывела до вызова, в ответ не попадает.
2. Собирает массив с ключом `messages`, в котором лежат все сообщения из [addMessage](add-message.md). Ключ есть всегда, даже когда сообщений нет.
3. Добавляет ключ `payload` с данными из [setPayload](set-payload.md), только если данные непустые.
4. Создает ответ [Json](../../../engine/response/json/index.md) и передает его в метод [Application::end](../../../application/end.md) с первым аргументом `200`.

Класс `Json` добавляет заголовок `Content-Type` со значением `application/json; charset=UTF-8`. Метод `Application::end` отправляет ответ и вызывает `Application::terminate`, который завершает скрипт функцией `exit`. Число `200` — код завершения скрипта, а не код ответа HTTP. Если код ответа HTTP задали раньше, ответ уйдет с этим кодом.

## Примеры

**Пример.** Код выводит строку до вызова, собирает ответ с сообщением и данными и отправляет его. Строка до вызова и строка после вызова в ответ не попадают:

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

- [UI\GridResponse::isSendable](is-sendable.md)
- [GridResponse::send](../../grid-response/send.md)
- [Application::end](../../../application/end.md)
