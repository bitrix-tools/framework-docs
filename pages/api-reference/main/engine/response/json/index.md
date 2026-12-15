---
title: Json — HTTP-ответ с данными в формате JSON
description: Класс Bitrix\Main\Engine\Response\Json кодирует данные в JSON, записывает их в тело HTTP-ответа и при отправке добавляет заголовок Content-Type application/json.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Json` — HTTP-ответ, тело которого содержит данные в формате JSON. Конструктор кодирует данные и записывает строку в тело ответа. Статус, заголовки и cookie задают методы родителя [HttpResponse](../../../http-response/index.md), например [setStatus](../../../http-response/set-status.md).

Объект `Json` возвращают из действия контроллера или передают в [Application::end](../../../application/end.md) в собственном AJAX-скрипте. Если действие контроллера возвращает не объект `HttpResponse`, например массив, ядро оборачивает результат в ответ [AjaxJson](../ajax-json/index.md) с ключами `status`, `data` и `errors`. Клиент получает ответ `Json` без обертки.

Метод `send` добавляет заголовок `Content-Type: application/json; charset=UTF-8` только перед отправкой. До вызова `send` в коллекции заголовков его нет.

Класс [Bitrix\Main\Web\Json](../../../web/json/index.md) только кодирует и разбирает строки JSON. Ответ клиенту он не формирует.

Подробнее — в статье [Контроллеры](../../../../../framework/controllers.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [setData](set-data.md) | Кодирует данные в JSON и записывает их в тело ответа | |

## Наследование

Класс наследует [HttpResponse](../../../http-response/index.md), а тот — абстрактный класс `Bitrix\Main\Response`.

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| `__construct($data = null, $options = 0)` | Запоминает флаги `json_encode` из `options` и передает данные в [setData](set-data.md). По умолчанию флаги равны `0`, а не константе `DEFAULT_OPTIONS` класса `Web\Json`. Как флаги влияют на кириллицу и символ `/`, описано на странице [setData](set-data.md) |
| `send()` | Добавляет заголовок `Content-Type: application/json; charset=UTF-8` и отправляет ответ. Текст, выведенный до `send`, клиент не получит. Если `Content-Type` задали раньше, клиент получит `application/json; charset=UTF-8` |

### Унаследованные методы

Методы заголовков, cookie и статуса работают как в классе [HttpResponse](../../../http-response/index.md#methods).

Методы `setContent`, `appendContent`, `getContent` и `clear` работают как в классе `Bitrix\Main\Response`. Они перечислены на странице [HttpResponse](../../../http-response/index.md#inherited-methods).

## Наследники

Класс [AjaxJson](../ajax-json/index.md) наследует `Json`. Он записывает данные в ключ `data` и добавляет ключи `status` и `errors`.

## Примеры

**Пример 1.** AJAX-скрипт без эпилога проверяет параметр запроса и отвечает в JSON. Метод `Application::end` отправляет ответ и завершает скрипт. Код ответа HTTP задает `setStatus`, первый аргумент `end` — код завершения скрипта:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Context;
use Bitrix\Main\Engine\Response\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$unitId = (int)Context::getCurrent()->getRequest()->get('unitId');

if ($unitId <= 0)
{
    $response = new Json(['error' => 'unitId is required']);
    $response->setStatus('400 Bad Request');
}
else
{
    $response = new Json(['id' => $unitId, 'unit' => 'kg']);
}

Application::getInstance()->end(0, $response);
```

Без параметра `unitId` код выведет `{"error":"unitId is required"}`. В HTTP-запросе клиент получит статус `400 Bad Request` и заголовок `Content-Type: application/json; charset=UTF-8`.

**Пример 2.** Код показывает, что заголовок `Content-Type` появляется только при отправке. Заголовки в консоли не видны, поэтому код выводит значения из коллекции заголовков. Текст, выведенный до `send`, метод удалит из буфера, поэтому код выводит его после отправки. Запустите код из командной строки. При работе через PHP-FPM метод `send` завершает запрос, и вывод после него клиент не получит:

```php
<?php
use Bitrix\Main\Engine\Response\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new Json(['unit' => 'kg']);
$response->setStatus(201);

$typeBeforeSend = $response->getHeaders()->get('Content-Type');
$body = $response->getContent();

$response->send();

echo PHP_EOL;
var_dump($typeBeforeSend, $body, $response->getStatus(), $response->getHeaders()->get('Content-Type'));
```

Код выведет тело ответа `{"unit":"kg"}`, затем `NULL`, `string(13) "{"unit":"kg"}"`, `int(201)` и `string(31) "application/json; charset=UTF-8"`.

## Смотрите также

- [HttpResponse](../../../http-response/index.md)
- [Application::end](../../../application/end.md)
- [Bitrix\Main\Web\Json](../../../web/json/index.md)
- [Контроллеры](../../../../../framework/controllers.md)
