---
title: AjaxJson — стандартный JSON-ответ AJAX-действия
description: Класс Bitrix\Main\Engine\Response\AjaxJson формирует JSON-ответ с ключами status, data и errors. Ядро возвращает его клиенту, если действие контроллера вернуло не объект HttpResponse.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `AjaxJson` — HTTP-ответ, тело которого содержит JSON с тремя ключами:

- `status` — статус ответа, например `success`,
- `data` — данные ответа,
- `errors` — массив ошибок [Error](../../../error/index.md).

Если действие контроллера вернуло массив, строку или другой результат, который не наследует [HttpResponse](../../../http-response/index.md), ядро само оборачивает его в `AjaxJson`. Когда контроллер собрал ошибки, ответ получает статус `error`. Создавайте объект `AjaxJson` в действии, если нужно вернуть статус `denied` или ошибки вместе с данными.

JS-метод `BX.ajax.runAction` выполняет обещание, только если `status` равен `success`. При другом статусе метод отклоняет обещание, и обработчик получает весь ответ.

Ответ с ошибкой не меняет код ответа HTTP. Класс не вызывает `setStatus`, код задают методы родителя [HttpResponse](../../../http-response/index.md). Если действие отклонил фильтр `Authentication`, `AccessCheck` или `Token`, клиент получит код 401 или 403 вместе со статусом `error`. Фильтр задает код у ответа контекста, и ядро переносит его в итоговый ответ.

Класс [Json](../json/index.md) отдает данные без обертки `status`, `data` и `errors`.

Подробнее — в статье [Контроллеры](../../../../../framework/controllers.md).

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `STATUS_SUCCESS` | `success` | Действие выполнено. Статус по умолчанию |
| `STATUS_DENIED` | `denied` | Действие запрещено, например у пользователя нет прав |
| `STATUS_ERROR` | `error` | Действие завершилось с ошибкой |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [createSuccess](create-success.md) | Создает ответ со статусом `success` | |
| [createError](create-error.md) | Создает ответ со статусом `error` и ошибками | |
| [createDenied](create-denied.md) | Создает ответ со статусом `denied` и ошибками | |
| [getErrors](get-errors.md) | Возвращает массив ошибок ответа | |
| [getErrorByCode](get-error-by-code.md) | Возвращает ошибку с заданным кодом | |

Методы `getErrors` и `getErrorByCode` входят в интерфейс `Bitrix\Main\Errorable`.

## Наследование

Класс наследует [Json](../json/index.md). Класс `Json` наследует [HttpResponse](../../../http-response/index.md), а `HttpResponse` — абстрактный класс `Bitrix\Main\Response`.

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| `__construct($data = null, $status = self::STATUS_SUCCESS, ?ErrorCollection $errorCollection = null)` | Запоминает статус и коллекцию ошибок, затем передает данные в `setData`. Заменяет пустой статус, например `null` или `''`, на `success`, другие строки записывает в ответ без проверки. Без коллекции ошибок создает пустую |
| `setData($data)` | Объявлен `final`. Записывает в тело ответа массив с ключами `status`, `data` и `errors`, данные попадают в ключ `data`. Берет ошибки из коллекции в момент вызова. Ошибку, которую добавили в коллекцию после создания ответа, тело ответа не покажет, пока код не вызовет `setData` еще раз. Кодирует значения так же, как [Json::setData](../json/set-data.md) |

Второй аргумент конструктора — статус, а не флаги `json_encode`, как у класса [Json](../json/index.md). Задать флаги кодирования нельзя, поэтому ответ всегда записывает кириллицу кодами `\uXXXX` и экранирует символ `/`.

### Унаследованные методы

Остальные методы класс получает от родителей:

- `send` работает как в классе [Json](../json/index.md#implemented-methods) и добавляет заголовок `Content-Type: application/json; charset=UTF-8`,
- методы заголовков, cookie и статуса работают как в классе [HttpResponse](../../../http-response/index.md#methods),
- `setContent`, `appendContent`, `getContent` и `clear` работают как в классе `Bitrix\Main\Response`, их список — на странице [HttpResponse](../../../http-response/index.md#inherited-methods).

## Наследники

Класс `Bitrix\Main\Engine\Response\HtmlContent` наследует `AjaxJson`. Он записывает в ключ `data` HTML-код и подключенные ресурсы — списки CSS- и JS-файлов, строки ресурсов и дополнительные параметры. Его наследник [Component](../component/index.md) берет HTML из компонента.

## Примеры

**Пример 1.** Действие контроллера возвращает ответ `denied`, если код единицы измерения не передали. Код запускает действие из консоли, поэтому `configureActions` отключает префильтры:

```php
<?php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\Response\AjaxJson;
use Bitrix\Main\Error;
use Bitrix\Main\ErrorCollection;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitController extends Controller
{
    public function configureActions()
    {
        return ['get' => ['prefilters' => []]];
    }

    public function getAction(string $code = '')
    {
        if ($code === '')
        {
            return AjaxJson::createDenied(new ErrorCollection([
                new Error('Unit code is required', 'UNIT_CODE_EMPTY'),
            ]));
        }

        return ['code' => $code, 'title' => 'Kilogram'];
    }
}

$controller = new DemoUnitController();
$response = $controller->run('get', [[]]);

echo $response->getContent();
```

Код выведет `{"status":"denied","data":null,"errors":[{"message":"Unit code is required","code":"UNIT_CODE_EMPTY","customData":null}]}`.

С параметром `code` действие вернет массив. В HTTP-запросе ядро обернет его в ответ со статусом `success`.

**Пример 2.** Если действие вернуло объект `HttpResponse`, в том числе `AjaxJson`, ядро отдает его клиенту как есть и не добавляет в него ошибки контроллера. Действие в примере добавляет ошибку и возвращает успешный ответ:

```php
<?php
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Engine\Response\AjaxJson;
use Bitrix\Main\Error;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitController extends Controller
{
    public function configureActions()
    {
        return ['save' => ['prefilters' => []]];
    }

    public function saveAction()
    {
        $this->addError(new Error('Sort must be a number', 'UNIT_SORT_INVALID'));

        return AjaxJson::createSuccess(['saved' => true]);
    }
}

$controller = new DemoUnitController();
$response = $controller->run('save', [[]]);

echo $response->getContent() . ' ' . count($controller->getErrors());
```

Код выведет `{"status":"success","data":{"saved":true},"errors":[]} 1`. Контроллер хранит одну ошибку, но клиент получит статус `success`. Если действие возвращает `AjaxJson`, передайте ошибки в метод [createError](create-error.md) или [createDenied](create-denied.md).

## Смотрите также

- [Json](../json/index.md)
- [Controller](../../controller/index.md)
- [ErrorCollection](../../../error-collection/index.md)
- [Контроллеры](../../../../../framework/controllers.md)
