---
title: Получить данные массивом JsonPayload::getData
description: Метод JsonPayload::getData возвращает массив данных из тела запроса в формате JSON. Если тела нет или его не удалось разобрать, массив пустой.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `JsonPayload::getData` возвращает данные из тела запроса в формате JSON обычным массивом PHP.

Сигнатура метода в классе `Bitrix\Main\Engine\JsonPayload`:

```php
public function getData()
```

## Возвращаемое значение

Метод возвращает массив. Ключи массива — ключи объекта JSON верхнего уровня. Вложенные объекты тоже становятся массивами. Если тело — массив JSON, ключи — номера от нуля.

Массив пустой в четырех случаях:

- тела нет,
- заголовок `Content-Type` не относится к JSON,
- тело не удалось разобрать,
- в теле не объект и не массив, например строка `"kg"`.

Метод не различает эти случаи и не сообщает об ошибке разбора.

## Особенности

- Метод получает словарь из метода [getDataList](get-data-list.md) и вызывает `toArray` этого словаря.
- Если на запрос действует фильтр, например фильтр модуля Проактивная защита, метод возвращает отфильтрованные значения. Чтобы получить исходное значение, вызовите метод `getRaw` словаря из `getDataList`.
- Метод не проверяет состав и типы полей. Проверяйте их в действии, прежде чем использовать.

## Примеры

**Пример.** Код создает запрос с данными JSON, передает его в контекст и читает поля. Блок `finally` возвращает прежний контекст:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\JsonPayload;
use Bitrix\Main\HttpContext;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\HttpResponse;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server(['REQUEST_METHOD' => 'POST', 'CONTENT_TYPE' => 'application/json']);
$request = new HttpRequest($server, [], [], [], [], ['code' => 'kg', 'sizes' => [1, 5]]);

$application = Application::getInstance();
$previousContext = $application->getContext();

try
{
    $context = new HttpContext($application);
    $context->initialize($request, new HttpResponse(), $server);
    $application->setContext($context);

    $data = (new JsonPayload())->getData();

    echo $data['code'] . ' ' . implode(',', $data['sizes']);
}
finally
{
    $application->setContext($previousContext);
}
```

Код выведет `kg 1,5`.

## Смотрите также

- [JsonPayload::getDataList](get-data-list.md)
- [JsonPayload::getRaw](get-raw.md)
