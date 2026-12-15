---
title: Получить тело запроса без разбора JsonPayload::getRaw
description: Метод JsonPayload::getRaw возвращает исходную строку тела запроса из потока php://input. Метод подходит для проверки подписи и поиска ошибок в JSON.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `JsonPayload::getRaw` возвращает тело запроса строкой, в том виде, в котором его прислал клиент. Метод вызывает [HttpRequest::getInput](../../http-request/get-input.md).

Используйте метод, когда нужна исходная строка, например чтобы проверить подпись тела. Для чтения полей используйте [getData](get-data.md) или [getDataList](get-data-list.md).

Сигнатура метода в классе `Bitrix\Main\Engine\JsonPayload`:

```php
public function getRaw()
```

## Возвращаемое значение

Метод возвращает строку с телом запроса. Если тела нет, например при запуске из консоли, метод возвращает пустую строку. Если поток прочитать не удалось, метод возвращает `false`.

## Особенности

- Метод не проверяет заголовок `Content-Type` и возвращает тело в любом формате, кроме `multipart/form-data`. Для POST-запроса с этим типом PHP оставляет поток пустым.
- Метод можно вызвать несколько раз за запрос. Он каждый раз возвращает тело целиком.
- Фильтры запроса не действуют на результат. Проверяйте данные из строки сами.

## Примеры

**Пример.** Код отличает пустое тело от тела, которое не удалось разобрать:

```php
<?php
use Bitrix\Main\Engine\JsonPayload;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$payload = new JsonPayload();
$raw = $payload->getRaw();

if ($raw === '' || $raw === false)
{
    echo 'No body';
}
elseif ($payload->getDataList()->isEmpty())
{
    echo 'No data in body';
}
else
{
    echo 'Data received';
}
```

При запуске из консоли код выведет `No body`. Для запроса с заголовком `Content-Type: application/json` и телом `{"code":"kg"}` код выведет `Data received`, а для поврежденного тела `{broken` — `No data in body`.

## Смотрите также

- [JsonPayload::getData](get-data.md)
- [HttpRequest::getInput](../../http-request/get-input.md)
