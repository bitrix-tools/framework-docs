---
title: HttpMethod — фильтр HTTP-метода запроса
description: Класс Bitrix\Main\Engine\ActionFilter\HttpMethod проверяет HTTP-метод запроса и не дает выполнить действие контроллера, если метод не разрешен.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\ActionFilter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `HttpMethod` — префильтр действия контроллера. Фильтр сравнивает HTTP-метод запроса со списком разрешенных и останавливает действие, если метода в списке нет. Например, действие, которое меняет данные, ограничивают методом `POST`. Класс финальный, наследовать его нельзя.

Контроллер включает `HttpMethod` в фильтры по умолчанию вместе с `Authentication` и [Csrf](../csrf/index.md) и разрешает в нем `GET` и `POST`. Чтобы задать свой список методов, передайте в `configureActions` объект `HttpMethod` с нужным массивом. Ключ `prefilters` заменяет весь набор по умолчанию, поэтому фильтр `Authentication` из него пропадет. Перечислите его в массиве сами.

Подробнее о фильтре — в разделе «Фильтр HTTP-методов» статьи [Префильтры и постфильтры](../../../../../framework/pre-post-filters.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [containsPostMethod](contains-post-method.md) | Проверяет, разрешает ли фильтр метод `POST` | |

## Как фильтр проверяет запрос

Фильтр работает в областях контроллера `Controller::SCOPE_AJAX` и `Controller::SCOPE_REST`. Если область контроллера `SCOPE_CLI`, контроллер не подключает фильтр.

Перед действием фильтр берет метод из запроса контроллера через `getRequest()->getRequestMethod()`. Фильтр сравнивает метод запроса со списком строго, с учетом регистра. Значение `'post'` в списке не совпадет с методом `POST`, поэтому задавайте методы константами класса.

Если метода нет в списке, фильтр:

1. Добавляет ошибку `Bitrix\Main\Error` с сообщением `Wrong method for current action` и кодом `invalid_http_method`.
2. Возвращает `EventResult` с типом `EventResult::ERROR`, и контроллер не выполняет действие.

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `METHOD_GET` | `GET` | Метод `GET` |
| `METHOD_POST` | `POST` | Метод `POST` |
| `METHOD_PUT` | `PUT` | Метод `PUT` |
| `METHOD_PATCH` | `PATCH` | Метод `PATCH` |
| `METHOD_DELETE` | `DELETE` | Метод `DELETE` |
| `METHOD_CONNECT` | `CONNECT` | Метод `CONNECT` |
| `METHOD_OPTIONS` | `OPTIONS` | Метод `OPTIONS` |
| `METHOD_TRACE` | `TRACE` | Метод `TRACE` |
| `ERROR_INVALID_HTTP_METHOD` | `invalid_http_method` | Код ошибки неразрешенного метода |

## Наследование

Класс наследует [Base](../base/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| `__construct(array $allowedMethods = [self::METHOD_GET])` | Параметр `allowedMethods` задает список разрешенных методов. Без аргумента фильтр разрешает только `GET` |
| `listAllowedScopes` | Возвращает `Controller::SCOPE_AJAX` и `Controller::SCOPE_REST` |
| `onBeforeAction` | Сравнивает HTTP-метод запроса со списком разрешенных и возвращает ошибку, если метода нет в списке |

### Унаследованные методы

Методы `className`, `bindAction`, `getAction`, `onAfterAction`, `getErrors` и `getErrorByCode` работают как в классе [Base](../base/index.md).

## Примеры

**Пример.** Действие `save` принимает только `POST`. Код запускает действие с GET-запросом, контроллер не выполняет действие и возвращает ошибку фильтра:

```php
<?php
use Bitrix\Main\Engine\ActionFilter\HttpMethod;
use Bitrix\Main\Engine\Controller;
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitController extends Controller
{
    public function configureActions()
    {
        return [
            'save' => [
                'prefilters' => [
                    new HttpMethod([HttpMethod::METHOD_POST]),
                ],
            ],
        ];
    }

    public function saveAction()
    {
        return ['saved' => true];
    }
}

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'GET'] + $_SERVER),
    [],
    [],
    [],
    []
);

$controller = new DemoUnitController($request);
var_dump($controller->run('save', []));

foreach ($controller->getErrors() as $error)
{
    echo $error->getCode() . ' ' . $error->getMessage();
}
```

Код выведет `NULL` и `invalid_http_method Wrong method for current action`.

## Смотрите также

- [Base](../base/index.md)
- [Csrf](../csrf/index.md)
- [Cors](../cors/index.md)
- [Controller::configureActions](../../controller/configure-actions.md)
- [Префильтры и постфильтры](../../../../../framework/pre-post-filters.md)
