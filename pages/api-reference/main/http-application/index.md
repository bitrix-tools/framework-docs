---
title: HttpApplication — приложение для HTTP-запросов
description: Класс Bitrix\Main\HttpApplication — наследник Application для HTTP-запросов. Класс создает контекст запроса, выполняет действия контроллеров и отправляет ответ.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `HttpApplication` — приложение ядра для HTTP-запросов. Пролог ядра сам создает объект этого класса. Чтобы получить объект в коде приложения, вызовите метод [Application::getInstance](../application/get-instance.md).

Класс реализует абстрактные методы [Application](../application/index.md) и добавляет метод [runController](run-controller.md). Этот метод выполняет действие контроллера и отправляет ответ. Ядро вызывает `runController` в двух случаях:

- при AJAX-запросе метод `run` находит контроллер по параметру `action` и передает его в `runController`,
- при запросе по маршруту файл `/bitrix/routing_index.php` передает в `runController` контроллер и действие из маршрута.

Большинству проектов хватает методов родителя, например `getContext` и `addBackgroundJob`. Вызывайте `runController`, только если точка входа проекта сама выбирает контроллер.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [runController](run-controller.md) | Выполняет действие контроллера, отправляет ответ и завершает скрипт | |
| [finish](finish.md) | Ничего не делает, тело метода пустое | |

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `EXCEPTION_UNKNOWN_CONTROLLER` | `221001` | Код исключения, если метод `run` не нашел контроллер для запроса. Ядро не пишет такое исключение в журнал, если режим отладки выключен |
| `EVENT_ON_RESPONSE_FINALIZED` | `onApplicationResponseFinalized` | Имя события модуля `main` о готовом ответе контроллера |

## Событие onApplicationResponseFinalized {#event}

Приложение отправляет событие, когда подготовило ответ контроллера, но еще не отправило его клиенту. К этому моменту приложение уже скопировало в ответ недостающие заголовки из контекста и вызвало метод [Controller::finalizeResponse](../engine/controller/finalize-response.md). Обработчик может изменить объект ответа, например добавить заголовок. Приложение не читает результат обработчика.

Обработчик получает два параметра события.

| Параметр | Тип | Описание |
| --- | --- | --- |
| response | `Bitrix\Main\HttpResponse` | Содержит ответ, который получит клиент |
| controller | [Controller](../engine/controller/index.md), `string` или `null` | Содержит объект контроллера. Если создать объект не удалось, содержит имя класса или `null` |

**Пример.** Обработчик события добавляет в ответ заголовок. Фоновая задача выполняется после отправки ответа и выводит значение заголовка:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\Event;
use Bitrix\Main\EventManager;
use Bitrix\Main\HttpApplication;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitController extends Controller
{
    public function configureActions()
    {
        return ['get' => ['prefilters' => []]];
    }

    public function getAction(): array
    {
        return ['unit' => 'kg'];
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    HttpApplication::EVENT_ON_RESPONSE_FINALIZED,
    function (Event $event)
    {
        $response = $event->getParameter('response');
        $response->addHeader('X-Demo-Unit', 'demo');

        Application::getInstance()->addBackgroundJob(
            function () use ($response)
            {
                echo "\n" . $response->getHeaders()->get('X-Demo-Unit');
            }
        );
    }
);

Application::getInstance()->runController(new DemoUnitController(), 'get');
```

Код выведет:

```text
{"status":"success","data":{"unit":"kg"},"errors":[]}
demo
```

## Наследование

Класс наследует [Bitrix\Main\Application](../application/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [initializeContext](../application/initialize-context.md) | Создает контекст `Bitrix\Main\HttpContext` с запросом [HttpRequest](../http-request/index.md), пустым ответом [HttpResponse](../http-response/index.md) и данными сервера. Читает из массива `params` ключи `get`, `post`, `files`, `cookie`, `server`, `env` |
| [start](../application/start.md) | Разбирает тело запроса в формате JSON методом [HttpRequest::decodeJson](../http-request/decode-json.md) |
| [run](../application/run.md) | Находит контроллер и действие по параметрам запроса и передает их в [runController](run-controller.md). Если контроллера нет, отправляет ответ JSON с ошибкой |
| [createExceptionHandlerOutput](../application/create-exception-handler-output.md) | Возвращает объект `Bitrix\Main\Diag\HttpExceptionHandlerOutput` |

### Унаследованные методы

Остальные методы работают как в классе [Application](../application/index.md#методы-класса).

## Смотрите также

- [Application](../application/index.md)
- [Controller](../engine/controller/index.md)
- [Объект приложения и контекст](../../../framework/app-and-context.md)
- [Контроллеры](../../../framework/controllers.md)
