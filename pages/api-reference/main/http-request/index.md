---
title: HttpRequest — HTTP-запрос
description: Класс Bitrix\Main\HttpRequest хранит параметры GET и POST, файлы, cookie, заголовки, данные JSON и сведения об адресе текущего HTTP-запроса.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 12.0.2

{% endnote %}

## Когда использовать

Класс `HttpRequest` хранит данные HTTP-запроса — параметры GET и POST, загруженные файлы, cookie, заголовки, данные JSON и переменные сервера. Код читает запрос через этот объект, а не через массивы `$_GET`, `$_POST`, `$_FILES`, `$_COOKIE` и `$_SERVER`.

Ядро создает объект в начале запроса, когда подключает `prolog_before.php`, и сохраняет его в контексте. Создавать объект конструктором для текущего запроса не нужно. Объект возвращают два вызова, и оба дают один и тот же экземпляр.

**Пример.** Код получает объект текущего запроса:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();
$sameRequest = Application::getInstance()->getContext()->getRequest();

var_dump($request === $sameRequest);
```

Код выведет `bool(true)`. Подробнее о вызовах — на страницах [Context::getRequest](../context/get-request.md) и [Context::getCurrent](../context/get-current.md).

При запуске скрипта из консоли ядро тоже создает объект, но параметры GET и POST пустые, а метод [getRequestMethod](get-request-method.md) возвращает `null`.

### Как выбрать метод чтения параметра

Параметр запроса читают тремя методами:

- [getQuery](get-query.md) — ищет параметр только в строке запроса, то есть в GET,
- [getPost](get-post.md) — ищет параметр только в параметрах POST,
- `get` — ищет параметр в общем массиве GET и POST. Метод объявлен в родительском классе [Bitrix\Main\Type\Dictionary](../type/dictionary/index.md).

Конструктор собирает общий массив из GET и POST функцией `array_merge`. Если параметр с одним именем пришел и в строке запроса, и в параметрах POST, метод `get` возвращает значение из POST. Чтобы не зависеть от этого порядка, читайте параметр методом того источника, из которого он должен прийти.

Данные JSON, cookie и файлы в общий массив не входят. Их читают методы [getJsonList](get-json-list.md), [getCookie](get-cookie.md) и [getFile](get-file.md).

Все три метода возвращают `null`, если параметра нет. Значение параметра — строка или массив, если имя в запросе задано с квадратными скобками, например `unit[]=kg`.

### Фильтры и исходные значения

Метод [Request::addFilter](../request/add-filter.md) пропускает данные запроса через фильтр и заменяет значения. Методы `getQuery`, `getPost` и `get` после этого возвращают отфильтрованные значения. Исходное значение возвращает метод `getRaw` словаря, например `$request->getQueryList()->getRaw('unit')`.

Подробнее о запросе и ответе — в статье [Запрос и ответ](../../../framework/request-response.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getQuery](get-query.md) | Возвращает параметр GET | |
| [getQueryList](get-query-list.md) | Возвращает все параметры GET | |
| [getPost](get-post.md) | Возвращает параметр POST | |
| [getPostList](get-post-list.md) | Возвращает все параметры POST | |
| [getFile](get-file.md) | Возвращает данные загруженного файла | |
| [getFileList](get-file-list.md) | Возвращает данные всех загруженных файлов | |
| [getJsonList](get-json-list.md) | Возвращает данные из тела запроса в формате JSON | |
| [isJson](is-json.md) | Проверяет, что тело запроса передано в формате JSON | |
| [decodeJson](decode-json.md) | Разбирает тело запроса в формате JSON без исключений | |
| [decodeJsonStrict](decode-json-strict.md) | Разбирает тело запроса в формате JSON и выбрасывает исключение при ошибке | |
| [getInput](get-input.md) | Возвращает необработанное тело запроса | 16.5.8 |
| [modifyByQueryString](modify-by-query-string.md) | Добавляет параметры из строки запроса | |
| [getSystemParameters](get-system-parameters.md) | Возвращает имена служебных параметров адреса | 15.5.10 |
| [getCookie](get-cookie.md) | Возвращает значение cookie сайта | |
| [getCookieList](get-cookie-list.md) | Возвращает все cookie сайта | |
| [getCookieRaw](get-cookie-raw.md) | Возвращает cookie по полному имени без обработки | |
| [getCookieRawList](get-cookie-raw-list.md) | Возвращает все cookie запроса без обработки | |
| [getCookiesMode](get-cookies-mode.md) | Возвращает выбор пользователя о постоянных cookie | |
| [getHeader](get-header.md) | Возвращает значение заголовка | |
| [getHeaders](get-headers.md) | Возвращает коллекцию заголовков | |
| [getUserAgent](get-user-agent.md) | Возвращает заголовок `User-Agent` | |
| [getAcceptedLanguages](get-accepted-languages.md) | Возвращает языки из заголовка `Accept-Language` | |
| [getRequestMethod](get-request-method.md) | Возвращает HTTP-метод запроса | |
| [isPost](is-post.md) | Проверяет, что запрос отправлен методом POST | |
| [isHttps](is-https.md) | Проверяет, что запрос пришел по HTTPS | |
| [getHttpHost](get-http-host.md) | Возвращает имя хоста без порта | |
| [getServerPort](get-server-port.md) | Возвращает порт сервера | |
| [getRemoteAddress](get-remote-address.md) | Возвращает IP-адрес клиента | |
| [getRequestUri](get-request-uri.md) | Возвращает запрошенный адрес | |
| [getDecodedUri](get-decoded-uri.md) | Возвращает запрошенный адрес с декодированным путем | 14.9.4 |
| [getScriptFile](get-script-file.md) | Возвращает файл скрипта с учетом обработки адреса через `urlrewrite.php` | 14.9.2 |

## Наследование

Класс наследует абстрактный класс [Request](../request/index.md). Класс `Request` наследует `Bitrix\Main\Type\ParameterDictionary`, а тот — [Bitrix\Main\Type\Dictionary](../type/dictionary/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| `__construct(Server $server, array $queryString, array $postData, array $files, array $cookies, array $jsonData = [])` | Принимает объект `Bitrix\Main\Server` и массивы GET, POST, файлов, cookie и данных JSON. Общий массив для метода `get` собирает из GET и POST, при совпадении имен берет значение из POST. Заголовки берет из переменных сервера `HTTP_*`, `CONTENT_TYPE` и `CONTENT_LENGTH`, заголовок с недопустимым именем или значением пропускает. Для текущего запроса объект создает ядро, в коде приложения конструктор нужен для тестов и примеров |
| [addFilter](../request/add-filter.md) | Вызывает фильтр дважды. Доступно с версии 14.0.0 |
| [getRequestedPage](../request/get-requested-page.md) | Вычисляет страницу по переменной `REQUEST_URI`, а не по `SCRIPT_NAME`. Декодирует путь функцией `rawurldecode`, к пути, который заканчивается на `/`, добавляет `index.php`. Если `REQUEST_URI` пустой, работает как `Request::getRequestedPage` |

Метод `addFilter` первый раз передает фильтру общий массив GET и POST, как `Request::addFilter`. Второй раз метод передает массив с ключами `get`, `post`, `files`, `cookie` и `json` и заменяет данные тех источников, ключи которых вернул фильтр. Если фильтр вернул `get` или `post`, метод заново собирает общий массив. После фильтра метод сбрасывает сохраненные значения `getRequestedPage` и `getRequestedPageDirectory`.

### Унаследованные методы

| Класс | Методы |
| --- | --- |
| [Request](../request/index.md) | `getServer`, `getPhpSelf`, `getScriptName`, `getRequestedPageDirectory`, `isAdminSection`, `isAjaxRequest` |
| `Bitrix\Main\Type\ParameterDictionary` | `getRaw`, `toArrayRaw` — возвращают значения до фильтра |
| [Bitrix\Main\Type\Dictionary](../type/dictionary/index.md) | `get`, `getValues`, `toArray`, `isEmpty` — читают общий массив GET и POST |

Если записать значение через `[]` или `unset` либо вызвать `set($name, $value)` или `setValues`, словарь выбросит исключение `Bitrix\Main\NotSupportedException`. Методы `set` с массивом и `clear` словарь наследует от `Dictionary`, они меняют данные без исключения — не используйте их для данных запроса.

## Смотрите также

- [Запрос и ответ](../../../framework/request-response.md)
- [Context](../context/index.md)
- [HttpResponse](../http-response/index.md)
- [HttpHeaders](../web/http-headers/index.md)
