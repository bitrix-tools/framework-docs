---
title: Cors — фильтр заголовков CORS
description: Класс Bitrix\Main\Engine\ActionFilter\Cors добавляет в ответ действия контроллера заголовки CORS, чтобы страницы другого сайта могли вызывать действие из браузера.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\ActionFilter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Cors` — фильтр действия контроллера, который добавляет в ответ заголовки CORS. Подключайте его к действию, которое вызывают из браузера со страниц другого сайта, например из виджета или формы на внешнем домене. Фильтр не проверяет запрос и не останавливает действие. Класс финальный (`final`) — наследовать его нельзя.

Подключите фильтр к действию в методе `configureActions` контроллера в ключе `prefilters`, `postfilters` или `+prefilters`. Аргументы конструктора задают сайт-источник и передачу cookie. Методы [setAllowedMethods](set-allowed-methods.md) и [setAllowedHeaders](set-allowed-headers.md) задают списки методов и заголовков запроса.

Фильтр можно подключить и атрибутом `Rule\Cors` у метода действия. Обязательно передайте в атрибут аргумент `credentials`. Без него атрибут передает в конструктор фильтра `null`, и PHP выбрасывает `TypeError`.

Подробнее о фильтре — в разделе «Фильтр CORS-настроек» статьи [Префильтры и постфильтры](../../../../../framework/pre-post-filters.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [setAllowedMethods](set-allowed-methods.md) | Задает HTTP-методы для заголовка `Access-Control-Allow-Methods` | |
| [setAllowedHeaders](set-allowed-headers.md) | Задает заголовки запроса для заголовка `Access-Control-Allow-Headers` | |

## Как фильтр добавляет заголовки {#headers}

Фильтр добавляет заголовки и до действия, и после него. Поэтому фильтр работает и в префильтрах, и в постфильтрах, во всех областях контроллера — `ajax`, `rest` и `cli`.

Сначала фильтр определяет сайт-источник. Это значение аргумента `origin` из конструктора. Если аргумент не передали или передали пустую строку, фильтр берет значение заголовка `Origin` из запроса текущего контекста `Context::getCurrent()->getRequest()`, а не из запроса контроллера. Если сайт-источник определить не удалось, фильтр не добавляет ни одного заголовка.

Затем фильтр добавляет заголовки в ответ текущего контекста [HttpResponse](../../../http-response/index.md):

| Заголовок | Значение | Когда фильтр добавляет заголовок |
| --- | --- | --- |
| `Access-Control-Allow-Origin` | Сайт-источник | Всегда |
| `Access-Control-Allow-Credentials` | `true` | Конструктор получил `credentials` = `true` |
| `Access-Control-Allow-Headers` | Заголовки через запятую без пробелов | Метод [setAllowedHeaders](set-allowed-headers.md) получил непустой массив |
| `Access-Control-Allow-Methods` | Методы через запятую без пробелов | Метод [setAllowedMethods](set-allowed-methods.md) получил непустой массив |

Фильтр не заменяет заголовок, который уже есть в ответе, и сравнивает имена заголовков без учета регистра. Фильтр не добавляет заголовок `Vary`.

После действия приложение [HttpApplication](../../../http-application/index.md) копирует заголовки текущего ответа в ответ действия методом [copyHeadersTo](../../../http-response/copy-headers-to.md). Приложение не заменяет заголовок, который действие уже задало в своем ответе.

Фильтр добавляет заголовки, даже если другой префильтр остановил действие. Контроллер вызывает все префильтры, и браузер получает заголовки CORS вместе с ошибкой.

{% note warning "" %}

Фильтр не сверяет заголовок `Origin` со списком сайтов и подставляет его значение в ответ как есть. Фильтр `new Cors(null, true)` разрешает странице любого сайта читать ответ на запрос, который браузер отправил с cookie пользователя. Для действия с данными пользователя передайте в конструктор адрес доверенного сайта.

{% endnote %}

## Предварительные запросы OPTIONS {#preflight}

Фильтр не обрабатывает предварительный запрос `OPTIONS` отдельно. Для такого запроса фильтр добавляет те же заголовки, а контроллер проверяет запрос остальными фильтрами и выполняет действие.

Фильтр [HttpMethod](../http-method/index.md) из набора по умолчанию разрешает только `GET` и `POST` и останавливает запрос `OPTIONS` с ошибкой `invalid_http_method`. Чтобы действие отвечало на предварительный запрос, разрешите метод `HttpMethod::METHOD_OPTIONS` в фильтре `HttpMethod` и проверьте метод запроса в действии.

## Наследование {#inheritance}

Класс наследует [Base](../base/index.md).

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| `__construct(?string $origin = null, bool $credentials = false)` | Параметр `origin` задает значение `Access-Control-Allow-Origin`, например `'*'` или `'https://example.com'`. Без аргумента фильтр берет значение из заголовка запроса `Origin`. Если `credentials` равен `true`, фильтр добавляет заголовок `Access-Control-Allow-Credentials` |
| `onBeforeAction` | Добавляет заголовки CORS до действия. Не возвращает результат и не останавливает действие |
| `onAfterAction` | Добавляет заголовки CORS после действия |

### Унаследованные методы {#inherited-methods}

Методы [className](../base/class-name.md), [listAllowedScopes](../base/list-allowed-scopes.md), [bindAction](../base/bind-action.md), [getAction](../base/get-action.md), [getErrors](../base/get-errors.md) и [getErrorByCode](../base/get-error-by-code.md) работают как в классе [Base](../base/index.md).

## Примеры

**Пример 1.** Публичное действие `list` отдает список единиц измерения странице сайта `https://example.com`. Ключ `prefilters` заменяет набор фильтров по умолчанию, поэтому действие доступно без аутентификации и проверки CSRF-токена. Фильтр `HttpMethod` разрешает только метод `GET`. Код выполняет действие с GET-запросом и читает заголовки ответа текущего контекста:

```php
<?php
use Bitrix\Main\Context;
use Bitrix\Main\Engine\ActionFilter\Cors;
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
            'list' => [
                'prefilters' => [
                    new HttpMethod([HttpMethod::METHOD_GET]),
                    new Cors('https://example.com'),
                ],
            ],
        ];
    }

    public function listAction()
    {
        return ['units' => ['kg', 'g']];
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
$result = $controller->run('list', []);
echo implode(', ', $result['units']) . PHP_EOL;

$headers = Context::getCurrent()->getResponse()->getHeaders();
echo $headers->get('Access-Control-Allow-Origin') . PHP_EOL;
var_dump($headers->get('Access-Control-Allow-Credentials'));
```

Код выведет `kg, g`, `https://example.com` и `NULL`.

Фильтр не добавил заголовок `Access-Control-Allow-Credentials`, потому что конструктор получил `credentials` = `false` по умолчанию.

**Пример 2.** Тот же контроллер получает предварительный запрос `OPTIONS`. Фильтр `HttpMethod` останавливает действие, а фильтр `Cors` все равно добавляет заголовок:

```php
<?php
use Bitrix\Main\Context;
use Bitrix\Main\Engine\ActionFilter\Cors;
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
            'list' => [
                'prefilters' => [
                    new HttpMethod([HttpMethod::METHOD_GET]),
                    new Cors('https://example.com'),
                ],
            ],
        ];
    }

    public function listAction()
    {
        return ['units' => ['kg', 'g']];
    }
}

$request = new HttpRequest(
    new Server(['REQUEST_METHOD' => 'OPTIONS'] + $_SERVER),
    [],
    [],
    [],
    []
);

$controller = new DemoUnitController($request);
var_dump($controller->run('list', []));

foreach ($controller->getErrors() as $error)
{
    echo $error->getCode() . PHP_EOL;
}

echo Context::getCurrent()->getResponse()->getHeaders()->get('Access-Control-Allow-Origin');
```

Код выведет `NULL`, `invalid_http_method` и `https://example.com`.

## Смотрите также

- [Base](../base/index.md)
- [HttpMethod](../http-method/index.md)
- [Controller::configureActions](../../controller/configure-actions.md)
- [HttpResponse::copyHeadersTo](../../../http-response/copy-headers-to.md)
- [Префильтры и постфильтры](../../../../../framework/pre-post-filters.md)
