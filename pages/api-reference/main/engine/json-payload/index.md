---
title: JsonPayload — данные JSON из тела запроса
description: Класс Bitrix\Main\Engine\JsonPayload дает действию контроллера данные из тела запроса в формате JSON. Ядро создает объект само, если действие объявляет аргумент этого типа.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `JsonPayload` нужен в действии контроллера, которое принимает тело запроса с заголовком `Content-Type: application/json`. Объявите в действии аргумент этого типа, и ядро передаст в него готовый объект. Так ядро делает, когда выполняет действие методом [HttpApplication::runController](../../http-application/run-controller.md), то есть для AJAX-запросов и маршрутов.

Обычные аргументы действия контроллер ищет в параметрах POST и GET. Он не подставляет в аргументы поля из тела JSON. Исключение — действие с фильтром `Bitrix\Main\Engine\ActionFilter\ContentType`, который добавляет поля JSON к параметрам действия.

Объект не хранит данные. Каждый метод читает текущий запрос из контекста, поэтому вне контроллера объект можно создать через `new JsonPayload()`. Класс финальный (`final`) — наследовать его нельзя.

Клиентский код передает данные в ключе `json` метода `BX.ajax.runAction`. Подробнее — в разделе [Получить JSON-тело запроса](../../../../framework/controllers.md#json-payload) статьи «Контроллеры».

**Пример.** Действие получает единицу измерения из тела запроса. В консоли тела нет, поэтому код создает запрос с готовыми данными JSON и передает его в контекст:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\JsonPayload;
use Bitrix\Main\HttpContext;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\HttpResponse;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitController extends Controller
{
    public function configureActions()
    {
        return ['add' => ['prefilters' => []]];
    }

    public function addAction(JsonPayload $payload): array
    {
        $data = $payload->getData();

        return ['added' => $data['code'] ?? null];
    }
}

$server = new Server(['REQUEST_METHOD' => 'POST', 'CONTENT_TYPE' => 'application/json']);
$request = new HttpRequest($server, [], [], [], [], ['code' => 'kg']);

$application = Application::getInstance();
$context = new HttpContext($application);
$context->initialize($request, new HttpResponse(), $server);
$application->setContext($context);

$application->runController(DemoUnitController::class, 'add');
```

Код выведет `{"status":"success","data":{"added":"kg"},"errors":[]}`.

В примере код отключает фильтры, чтобы запустить действие из консоли. В своем контроллере оставьте фильтры, которые проверяют авторизацию и токен CSRF.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getData](get-data.md) | Возвращает данные из тела JSON массивом | |
| [getDataList](get-data-list.md) | Возвращает данные из тела JSON словарем [ParameterDictionary](../../type/parameter-dictionary/index.md) | |
| [getRaw](get-raw.md) | Возвращает тело запроса без разбора | |

## Смотрите также

- [HttpRequest::getJsonList](../../http-request/get-json-list.md)
- [Controller](../controller/index.md)
- [Контроллеры](../../../../framework/controllers.md)
