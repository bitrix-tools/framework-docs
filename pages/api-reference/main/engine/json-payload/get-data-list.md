---
title: Получить словарь данных JsonPayload::getDataList
description: Метод JsonPayload::getDataList возвращает данные из тела запроса в формате JSON словарем ParameterDictionary. Словарь хранит значения до фильтра и после него.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `JsonPayload::getDataList` возвращает данные из тела запроса в формате JSON словарем. Это тот же словарь, который возвращает метод [HttpRequest::getJsonList](../../http-request/get-json-list.md) текущего запроса.

Используйте словарь вместо массива из [getData](get-data.md), если поля могут отсутствовать. Метод `get` словаря возвращает для такого поля `null` без предупреждения PHP.

Сигнатура метода в классе `Bitrix\Main\Engine\JsonPayload`:

```php
public function getDataList()
```

## Возвращаемое значение

Метод возвращает объект [ParameterDictionary](../../type/parameter-dictionary/index.md). Словарь пустой в четырех случаях:

- тела нет,
- заголовок `Content-Type` не относится к JSON,
- тело не удалось разобрать,
- в теле не объект и не массив, например строка `"kg"`.

Для чтения полей используйте методы словаря.

| Метод словаря | Описание |
| --- | --- |
| [get](../../type/dictionary/get.md) | Возвращает значение поля после фильтра или `null`, если поля нет |
| [getRaw](../../type/parameter-dictionary/get-raw.md) | Возвращает значение поля до первого фильтра |

## Примеры

**Пример.** Фильтр запроса убирает теги из данных JSON. Код читает поле после фильтра, до фильтра и поле, которого нет. Блок `finally` возвращает прежний контекст:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\JsonPayload;
use Bitrix\Main\HttpContext;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\HttpResponse;
use Bitrix\Main\Server;
use Bitrix\Main\Type\IRequestFilter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoTagFilter implements IRequestFilter
{
    public function filter(array $values)
    {
        return ['json' => array_map('strip_tags', $values['json'] ?? [])];
    }
}

$server = new Server(['REQUEST_METHOD' => 'POST', 'CONTENT_TYPE' => 'application/json']);
$request = new HttpRequest($server, [], [], [], [], ['title' => '<b>Kilogram</b>']);
$request->addFilter(new DemoTagFilter());

$application = Application::getInstance();
$previousContext = $application->getContext();

try
{
    $context = new HttpContext($application);
    $context->initialize($request, new HttpResponse(), $server);
    $application->setContext($context);

    $list = (new JsonPayload())->getDataList();

    echo $list->get('title') . "\n";
    echo $list->getRaw('title') . "\n";
    echo var_export($list->get('code'), true);
}
finally
{
    $application->setContext($previousContext);
}
```

Код выведет:

```text
Kilogram
<b>Kilogram</b>
NULL
```

## Смотрите также

- [JsonPayload::getData](get-data.md)
- [HttpRequest::getJsonList](../../http-request/get-json-list.md)
- [Request::addFilter](../../request/add-filter.md)
