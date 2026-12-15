---
title: Выполнить действие контроллера HttpApplication::runController
description: Метод HttpApplication::runController выполняет действие контроллера, отправляет ответ клиенту и завершает скрипт. Исключения метод превращает в ответ JSON со статусом error.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpApplication::runController` выполняет действие контроллера с параметрами текущего запроса, отправляет ответ и завершает скрипт. Так ядро обрабатывает AJAX-запросы и маршруты, которые ведут на контроллер. Метод финальный (`final`) — переопределить его нельзя.

Сигнатура метода в классе `Bitrix\Main\HttpApplication`:

```php
final public function runController($controller, $action): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| controller\* | `Bitrix\Main\Engine\Controller` или `string` | Задает объект контроллера или полное имя его класса. По имени класса метод сам создает объект с областью `Controller::SCOPE_AJAX` и текущим пользователем |
| action\* | `string` | Задает имя действия без суффикса `Action`, например `get` для метода `getAction` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод завершает скрипт и не возвращает управление. Код после вызова не выполнится.

Ответ клиенту зависит от результата действия.

| Результат действия | Ответ |
| --- | --- |
| Объект `HttpResponse` или его наследник | Этот же объект, даже если контроллер собрал ошибки |
| Другое значение, ошибок нет | [AjaxJson](../engine/response/ajax-json/index.md) со статусом `success` и результатом в ключе `data` |
| Другое значение, есть ошибки | [AjaxJson](../engine/response/ajax-json/index.md) со статусом `error`, результатом в ключе `data` и списком ошибок в ключе `errors` |

## Особенности

Метод выполняет шаги по порядку.

1. Создает объект контроллера, если код передал имя класса.
2. Регистрирует правила автоподстановки для аргументов действия. После этого действие может принимать объекты `PageNavigation`, [JsonPayload](../engine/json-payload/index.md) и [CurrentUser](../engine/current-user/index.md).
3. Выполняет действие методом [Controller::run](../engine/controller/run.md).
4. Копирует в ответ cookie, статус и недостающие заголовки из ответа контекста. Заголовки `Content-Type`, `Content-Length` и `Content-Encoding` не копирует.
5. Вызывает метод [Controller::finalizeResponse](../engine/controller/finalize-response.md) и отправляет событие [onApplicationResponseFinalized](index.md#event).
6. Отправляет ответ и завершает скрипт методом [Application::end](../application/end.md).

### Аргументы действия

Контроллер ищет аргументы действия сначала в параметрах POST, затем в параметрах GET. Если в запросе есть заголовок `BX-Ajax-QB`, контроллер ищет аргументы только в данных JSON из параметра POST `bx_data`.

### Обработка исключений

Если код первых трех шагов выбросил исключение, клиент получает ответ со статусом `error`. Метод `Controller::run` перехватывает исключения из действия, а `runController` — остальные, например при создании контроллера.

Текст ошибки в ответе зависит от режима отладки. Режим включает ключ `debug` в секции `exception_handling` файла `.settings.php`.

- Без режима отладки ответ содержит текст `Internal server error.` и код исключения. Для некоторых исключений из действия, например `ArgumentException`, клиент получает исходный текст. Не помещайте в такие исключения внутренние данные. Подробнее — на странице [Controller::run](../engine/controller/run.md).
- В режиме отладки клиент получает текст исключения и его подробности.

Метод `runController` пишет в журнал исключения, которые перехватил сам. Без режима отладки он пропускает ошибки подбора аргументов `BinderArgumentException` и неверную подпись `BadSignatureException`.

## Примеры

**Пример 1.** Код передает параметр в запросе и выполняет действие контроллера:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Controller;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitController extends Controller
{
    public function configureActions()
    {
        return ['get' => ['prefilters' => []]];
    }

    public function getAction(string $code): array
    {
        return ['unit' => $code];
    }
}

$application = Application::getInstance();
$application->getContext()->getRequest()->modifyByQueryString('code=kg');

$application->runController(DemoUnitController::class, 'get');

echo 'never';
```

Код выведет `{"status":"success","data":{"unit":"kg"},"errors":[]}`. Строки `never` в выводе нет, потому что метод завершил скрипт.

В примере код отключает фильтры, чтобы запустить действие из консоли. В своем контроллере оставьте фильтры, которые проверяют авторизацию и токен CSRF.

**Пример 2.** Код передает класс, который не наследует `Controller`:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Application::getInstance()->runController(Result::class, 'get');
```

Код выведет `{"status":"error","data":null,"errors":[{"message":"Internal server error.","code":500,"customData":null}]}`. В режиме отладки в ответе будет текст исключения `Bitrix\Main\ObjectException`.

## Смотрите также

- [Application::run](../application/run.md)
- [Controller::run](../engine/controller/run.md)
- [Контроллеры](../../../framework/controllers.md)
