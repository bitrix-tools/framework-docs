---
title: Отправить ответ Response::send
description: Метод Response::send передает тело ответа в метод flush, который выводит его клиенту. Скрипт после вызова продолжает работу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Response::send` отправляет тело ответа. Для этого `send` вызывает метод [flush](flush.md) с телом, которое вернул бы метод [getContent](get-content.md).

Сигнатура метода в классе `Bitrix\Main\Response`:

```php
public function send()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод не завершает скрипт. Чтобы отправить ответ, выполнить фоновые задачи и завершить приложение, вызывайте метод [Application::end](../application/end.md) — он сам вызывает `send`.
- Что именно уходит клиенту, зависит от наследника. Объект [HttpResponse](../http-response/index.md) в методе `flush` очищает буферы вывода и отправляет статус, заголовки и cookie перед телом.
- Некоторые классы ответов контроллеров переопределяют метод. Например, [Json](../engine/response/json/index.md) перед отправкой добавляет заголовок `Content-Type: application/json; charset=UTF-8`.

## Примеры

**Пример.** Класс `ConsoleResponse` наследует `Response` и выводит тело через `echo`, как базовый класс. Код задает тело, отправляет ответ и продолжает работу:

```php
<?php
use Bitrix\Main\Response;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class ConsoleResponse extends Response
{
}

$response = new ConsoleResponse();
$response->setContent('Unit: kg');
$response->send();

echo PHP_EOL . 'done';
```

Код выведет:

```text
Unit: kg
done
```

## Смотрите также

- [Response::flush](flush.md)
- [Application::end](../application/end.md)
- [HttpResponse](../http-response/index.md)
