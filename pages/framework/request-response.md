---
title: Request и Response
description: 'Как получить параметры, файлы и cookie запроса через HttpRequest, сформировать ответ через HttpResponse и выбрать класс ответа: Json, AjaxJson, Component, Redirect, файл или архив.'
---

Объект запроса `HttpRequest` дает доступ к GET- и POST-параметрам, загруженным файлам, cookie и данным о запрошенной странице. Объект ответа `HttpResponse` хранит статус, заголовки, cookie и содержимое, которые сайт отправит клиенту. Используйте эти объекты вместо `$_GET`, `$_POST`, `$_FILES`, `$_COOKIE`, `header()` и `setcookie()` в коде модулей, компонентов и контроллеров.

Как вернуть ответ из действия контроллера, описано в статье [Контроллеры](controllers.md).

## Запрос (Request) {#request}

Метод `Context::getCurrent()->getRequest()` возвращает объект текущего запроса из [контекста приложения](app-and-context.md) — для HTTP-запроса это объект класса `Bitrix\Main\HttpRequest`. Методы из раздела вызывайте у полученного объекта. В подсказке типа указывайте `HttpRequest`, потому что методы `getQuery()`, `getPost()`, `getFile()` и `getCookie()` есть только у него.

Получите объект запроса из контекста приложения или из текущего контекста:

```php
use Bitrix\Main\Application;
use Bitrix\Main\Context;

$context = Application::getInstance()->getContext();
$request = $context->getRequest();

// или короче
$request = Context::getCurrent()->getRequest();
```

### Параметры запроса

Метод `get()` возвращает параметр из объединенных GET- и POST-данных. При совпадении имен используется значение из POST. Параметры запроса доступны только для чтения. Вызов `set('param', $value)` или запись `$request['param'] = $value` бросает исключение `\Bitrix\Main\NotSupportedException`.

Методы получения одного значения возвращают `null`, если параметра, файла или cookie с таким именем в запросе нет. Методы `getQueryList()`, `getPostList()`, `getFileList()` и `getCookieList()` возвращают объект [\Bitrix\Main\Type\ParameterDictionary](https://docs.1c-bitrix.ru/api/classes/Bitrix-Main-Type-ParameterDictionary.html). Метод `toArray()` этого объекта возвращает значения массивом.

-  Получить параметр GET или POST. Метод `get()` возвращает строку, массив или `null`.

    **Пример.** Код получает значение параметра `param` из GET- или POST-данных:

    ```php
    $value = $request->get('param');
    ```

-  Получить GET-параметры. Метод `getQuery()` возвращает строку, массив или `null`.

    **Пример.** Код получает GET-параметр `param` и массив всех GET-параметров:

    ```php
    $value = $request->getQuery('param'); // получить параметр param
    $values = $request->getQueryList()->toArray(); // получить массив всех параметров
    ```

-  Получить POST-параметры. Метод `getPost()` возвращает строку, массив или `null`.

    **Пример.** Код получает POST-параметр `param` и массив всех POST-параметров:

    ```php
    $value = $request->getPost('param'); // получить параметр param
    $values = $request->getPostList()->toArray(); // получить массив всех параметров
    ```

-  Получить загруженный файл. Метод `getFile()` возвращает массив в формате `$_FILES` с ключами `name`, `type`, `tmp_name`, `error`, `size` или `null`.

    **Пример.** Код получает файл из поля формы `param` и массив всех загруженных файлов:

    ```php
    $file = $request->getFile('param'); // получить файл из поля формы param
    $files = $request->getFileList()->toArray(); // получить массив всех загруженных файлов
    ```

-  Получить значение cookie. Метод `getCookie()` возвращает значение или `null`.

    **Пример.** Код получает cookie `param` и массив всех cookie сайта:

    ```php
    $value = $request->getCookie('param'); // получить cookie param
    $values = $request->getCookieList()->toArray(); // получить массив всех cookie сайта
    ```

    Метод `getCookie()` читает только cookie с префиксом сайта, по умолчанию `BITRIX_SM_`, и принимает имя без префикса. Cookie, которую добавил `$response->addCookie(new Cookie('display_mode', 'compact'))`, в следующем запросе вернет `getCookie('display_mode')`.

    Cookie без префикса читайте методом `getCookieRaw()` по полному имени. Метод возвращает значение cookie или `null`, если cookie с таким именем нет. Подробнее — в статье [Cookie-файлы](cookies.md#cookie-prefix).

-  Получить JSON-тело запроса. Метод `getJsonList()` возвращает разобранное тело запроса с `Content-Type: application/json` объектом `ParameterDictionary`. Метод разбирает тело и для типов с суффиксом `+json`, например `application/ld+json`. Если тело не JSON или заголовок `Content-Type` другой, объект пустой.

    Методы `get()` и `getPost()` данные из JSON-тела не возвращают.

    **Пример.** Код получает JSON-тело запроса массивом и значение ключа `status`:

    ```php
    $json = $request->getJsonList()->toArray(); // массив из JSON-тела запроса
    $status = $request->getJsonList()->get('status'); // значение ключа status или null
    ```

    В действии контроллера JSON-тело принимает аргумент `JsonPayload` — подробнее в разделе [Получить JSON-тело запроса](controllers.md#json-payload) статьи «Контроллеры».

### Данные о запросе

-  Получить метод запроса. Метод `getRequestMethod()` возвращает HTTP-метод запроса строкой, например `GET` или `POST`.

    **Пример.** Код получает HTTP-метод текущего запроса:

    ```php
    $method = $request->getRequestMethod();
    ```

-  Проверить тип запроса. Методы `isPost()`, `isAjaxRequest()` и `isHttps()` возвращают `true` или `false`. Отдельного метода для GET-запроса нет, поэтому сравните результат `getRequestMethod()` со строкой `'GET'`.

    **Пример.** Код проверяет метод, тип и протокол запроса:

    ```php
    $flag = $request->getRequestMethod() === 'GET'; // вернет true, если GET-запрос
    $flag = $request->isPost(); // вернет true, если POST-запрос
    $flag = $request->isAjaxRequest(); // вернет true, если AJAX-запрос
    $flag = $request->isHttps(); // вернет true, если HTTPS-запрос
    ```

    Метод `isAjaxRequest()` возвращает `true`, если в запросе есть заголовок `X-Requested-With: XMLHttpRequest` или заголовок `BX-Ajax`. Запрос без этих заголовков метод не считает AJAX-запросом, даже если его отправил JavaScript.

    Метод `isHttps()` возвращает `true`, если запрос пришел по HTTPS, на порт 443 или в секции `https_request` файла `.settings.php` задано `true`.

-  Получить заголовок запроса. Метод `getHeader()` принимает имя заголовка без учета регистра и возвращает строку или `null`, если заголовка нет. Метод `getHeaders()` возвращает все заголовки объектом [`HttpHeaders`](../api-reference/main/web/http-headers/index.md).

    **Пример.** Код получает значение заголовка `X-Custom-Token`:

    ```php
    $token = $request->getHeader('X-Custom-Token'); // строка или null
    ```

-  Получить IP-адрес и браузер клиента. Метод `getRemoteAddress()` возвращает IP-адрес, с которого пришел запрос. Метод `getUserAgent()` возвращает значение заголовка `User-Agent` или `null`, если заголовка нет.

    **Пример.** Код получает IP-адрес и значение `User-Agent` клиента:

    ```php
    $ip = $request->getRemoteAddress(); // например, "192.0.2.10"
    $userAgent = $request->getUserAgent();
    ```

### Данные о запрошенной странице

Примеры значений в комментариях даны для запроса `/catalog/category/?param=value`.

-  Проверить нахождение в административном разделе. Метод `isAdminSection()` возвращает `true` для страниц из папок `/bitrix/admin/` и `/bitrix/updates/`, а также если на странице определена константа `ADMIN_SECTION` или `BX_PUBLIC_TOOLS` со значением `true`.

    **Пример.** Код проверяет, открыта ли страница административного раздела:

    ```php
    $flag = $request->isAdminSection(); // вернет true, если находимся в административном разделе
    ```

-  Получить запрошенный адрес. Метод `getRequestUri()` возвращает адрес вместе со строкой параметров.

    **Пример.** Код получает запрошенный адрес. В комментарии — результат:

    ```php
    $requestUri = $request->getRequestUri(); // "/catalog/category/?param=value"
    ```

-  Получить запрошенную страницу. Метод `getRequestedPage()` возвращает путь без строки параметров. Если путь заканчивается на `/`, метод добавляет к нему `index.php`.

    **Пример.** Код получает путь запрошенной страницы. В комментарии — результат:

    ```php
    $requestPage = $request->getRequestedPage(); // "/catalog/category/index.php"
    ```

-  Получить папку запрошенной страницы. Метод `getRequestedPageDirectory()` возвращает путь с `/` в конце.

    **Пример.** Код получает папку запрошенной страницы. В комментарии — результат:

    ```php
    $rDir = $request->getRequestedPageDirectory(); // "/catalog/category/"
    ```

### Вывести параметр запроса в HTML {#escape-output}

Экранируйте данные при выводе в HTML. Метод `getQuery()` может вернуть строку, массив или `null`, поэтому перед выводом проверьте, что значение — строка. Используйте `htmlspecialcharsbx()` или [`\Bitrix\Main\Text\HtmlFilter::encode()`](../api-reference/main/text/html-filter/encode.md) — подробнее в статье [XSS](../security/xss.md).

Выведите строковое значение email через `htmlspecialcharsbx()`:

```php
use Bitrix\Main\Context;

$email = Context::getCurrent()->getRequest()->getQuery('email');

if (is_string($email))
{
    echo htmlspecialcharsbx($email);
}
```

Выведите то же значение через `HtmlFilter::encode()`:

```php
use Bitrix\Main\Context;
use Bitrix\Main\Text\HtmlFilter;

$email = Context::getCurrent()->getRequest()->getQuery('email');

if (is_string($email))
{
    echo HtmlFilter::encode($email);
}
```

## Ответ (Response) {#response}

Класс [\Bitrix\Main\HttpResponse](../api-reference/main/http-response/index.md) хранит статус, заголовки, cookie и содержимое HTTP-ответа. Методы класса вызывайте через объект ответа из текущего [контекста приложения](app-and-context.md):

```php
use Bitrix\Main\Context;

$response = Context::getCurrent()->getResponse();
```

Методы `addHeader()`, `setHeaders()`, `addCookie()`, `setStatus()` и `setContent()` возвращают тот же объект ответа, поэтому вызовы можно объединять в цепочку.

Ответ текущей страницы меняйте через `Context::getCurrent()->getResponse()`. Новый объект ответа создают через `new HttpResponse()` или через классы ответов `Json`, `AjaxJson`, `Component`, `File`, `BFile`, `ResizedImage`, `Zip\Archive` и `Redirect` из раздела [Стандартные форматы ответов](#response-formats). Отправить такой объект можно тремя способами:

-  передать в `Application::getInstance()->end(0, $response)` — метод отправит ответ и завершит выполнение скрипта,

-  вызвать у него метод `send()` — метод отправит ответ, код после вызова продолжит выполняться, но его вывод клиент не получит. Файловые ответы `File`, `BFile` и `ResizedImage` после отправки файла завершают выполнение скрипта,

-  вернуть из действия контроллера — подробнее в статье [Контроллеры](controllers.md).

Заголовки и cookie, добавленные в ответ текущей страницы, новый объект ответа не получает. Чтобы перенести их, вызовите `copyHeadersTo($response)` у ответа страницы и передайте новый объект.

### HTTP-заголовки ответа {#response-headers}

Заголовки ответа хранит объект [`\Bitrix\Main\Web\HttpHeaders`](../api-reference/main/web/http-headers/index.md).

-  Добавить заголовок. Метод `addHeader()` добавляет заголовок в ответ. Если заголовок с таким именем уже есть, клиент получит последнее добавленное значение. Если имя пустое, метод бросает исключение `\Bitrix\Main\ArgumentNullException`. Если имя содержит недопустимые символы или значение содержит перевод строки, метод бросает исключение `\InvalidArgumentException`.

    **Пример.** Код добавляет в ответ заголовок `X-Robots-Tag` со значением `noindex`:

    ```php
    $response->addHeader('X-Robots-Tag', 'noindex');
    ```

-  Заменить значение заголовка. Метод `set()` коллекции заголовков удаляет прежние значения и записывает новое.

    **Пример.** Код заменяет значение заголовка `Content-Type`:

    ```php
    $response->getHeaders()->set('Content-Type', 'text/plain; charset=UTF-8');
    ```

-  Заменить все заголовки. Метод `setHeaders()` заменяет коллекцию заголовков ответа целиком.

    **Пример.** Код создает коллекцию с одним заголовком `Content-Type` и заменяет ею все заголовки ответа:

    ```php
    $headers = new \Bitrix\Main\Web\HttpHeaders();
    $headers->add('Content-Type', 'text/plain; charset=UTF-8');
    $response->setHeaders($headers);
    ```

-  Получить заголовки. Метод `getHeaders()` возвращает объект `HttpHeaders`.

    **Пример.** Код получает заголовки ответа и значение заголовка `Content-Type`:

    ```php
    $headers = $response->getHeaders();
    $contentType = $headers->get('Content-Type'); // строка или null, если заголовка нет
    ```

### Статус ответа {#response-status}

Если статус не задан, клиент получает статус `200 OK`.

-  Установить статус. Метод `setStatus()` принимает строку с кодом и текстом статуса или код числом. Для `setStatus(404)` клиент получит статус `404 Not Found`. Если строка не начинается с числового кода, метод не меняет статус и не сообщает об ошибке.

    **Пример.** Код устанавливает статус ответа `404 Not Found` строкой и числом:

    ```php
    $response->setStatus('404 Not Found');
    $response->setStatus(404); // то же самое
    ```

### Cookie ответа {#response-cookie}

Cookie ответа — объекты класса `\Bitrix\Main\Web\Cookie`. Параметры cookie описаны в статье [Cookie-файлы](cookies.md).

-  Добавить cookie. Конструктор `Cookie` добавляет к имени префикс сайта, по умолчанию `BITRIX_SM_`. Cookie `display_mode` браузер получит под именем `BITRIX_SM_display_mode`.

    **Пример.** Код добавляет в ответ cookie `display_mode` со значением `compact`:

    ```php
    $cookie = new \Bitrix\Main\Web\Cookie('display_mode', 'compact');
    $response->addCookie($cookie);
    ```

-  Получить cookie ответа. Метод `getCookies()` возвращает массив объектов `Cookie`.

    **Пример.** Код получает cookie, добавленные в ответ:

    ```php
    $cookies = $response->getCookies();
    ```

### Содержимое ответа {#response-content}

Содержимое — тело ответа, которое получит клиент.

-  Установить содержимое. Метод `setContent()` принимает строку, число, `null` или объект с методом `__toString()`. Для другого типа, например массива, метод бросает исключение `\Bitrix\Main\ArgumentTypeException`. Чтобы вернуть массив, используйте ответ [Json](#response-json).

    **Пример.** Код устанавливает текстовое содержимое ответа:

    ```php
    $response->setContent('Hello, world!');
    ```

-  Получить содержимое. Метод `getContent()` возвращает строку или `null`, если содержимое не задано.

    **Пример.** Код получает содержимое ответа:

    ```php
    $content = $response->getContent();
    ```

**Пример.** Код формирует текстовый ответ с cookie и завершает приложение. Метод `Application::end(0, $response)` отправляет подготовленный ответ.

```php
use Bitrix\Main\Application;
use Bitrix\Main\Context;
use Bitrix\Main\Web\Cookie;

$response = Context::getCurrent()->getResponse();
$response->getHeaders()->set('Content-Type', 'text/plain; charset=UTF-8'); // заменить заголовок
$response->addCookie(new Cookie('display_mode', 'compact')); // добавить cookie
$response->setContent('Hello, world!'); // установить контент

Application::getInstance()->end(0, $response);
```

### Стандартные форматы ответов {#response-formats}

Классы `Json`, `AjaxJson` и `Component` из пространства имен `Bitrix\Main\Engine\Response` наследуют `HttpResponse` и формируют содержимое ответа из переданных данных. Выберите класс по формату, который ждет клиент:

-  [Json](#response-json) — произвольный JSON без служебных полей,

-  [AjaxJson](#response-ajaxjson) — JSON со статусом и ошибками для `BX.ajax.runAction` и `BX.ajax.runComponentAction`,

-  [Component](#response-component) — HTML компонента и подключаемые ресурсы в формате `AjaxJson`.

Примеры вызова `BX.ajax.runAction` и возврата ответов из действий приведены в статье [Контроллеры](controllers.md).

#### Json {#response-json}

Класс [Json](https://docs.1c-bitrix.ru/api/classes/Bitrix-Main-Engine-Response-Json.html) формирует JSON-ответ из данных. Конструктор принимает данные и вторым аргументом флаги `json_encode()`, по умолчанию `0`. При отправке ответ добавляет заголовок `Content-Type: application/json; charset=UTF-8`.

С флагами по умолчанию кириллица попадает в ответ в виде последовательностей `\uXXXX`. Чтобы передать ее как есть, укажите флаг `JSON_UNESCAPED_UNICODE`.

Если строка в данных содержит некорректную последовательность UTF-8, конструктор бросает исключение `\Bitrix\Main\ArgumentException`.

Класс `Json` превращает объекты `Bitrix\Main\Type\DateTime` и `Bitrix\Main\Type\Date` из данных в строку формата ISO 8601, объект `Bitrix\Main\Web\Uri` — в строку адреса, объект `Bitrix\Main\UI\PageNavigation` — в массив с ключами `currentPage`, `pageSize` и `recordCount`.

**Пример.** Код формирует JSON-ответы из строки, массива с кириллицей и массива и отправляет последний ответ клиенту. В комментариях — тело ответа:

```php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\Json;

$text = new Json('ping-pong');
// "ping-pong"

$unicode = new Json(['status' => 'Черновик'], JSON_UNESCAPED_UNICODE);
// {"status":"Черновик"}

$response = new Json([
    'id' => 2208,
    'type' => 'license',
]);
// {"id":2208,"type":"license"}

Application::getInstance()->end(0, $response);
```

#### AjaxJson {#response-ajaxjson}

Класс [AjaxJson](https://docs.1c-bitrix.ru/api/classes/Bitrix-Main-Engine-Response-AjaxJson.html) формирует JSON-ответ с ключами `status`, `data` и `errors`. Конструктор принимает аргументы:

-  `$data` — данные для ключа `data`, по умолчанию `null`,

-  `$status` — статус для ключа `status`, по умолчанию `AjaxJson::STATUS_SUCCESS`,

-  `$errorCollection` — коллекция ошибок [ErrorCollection](../api-reference/main/error-collection/index.md) для ключа `errors`, по умолчанию пустая.

Статус задают константы класса:

-  `STATUS_SUCCESS` — значение `success` для успешного ответа,

-  `STATUS_ERROR` — значение `error` для ответа с ошибкой,

-  `STATUS_DENIED` — значение `denied` для ответа с отказом.

Статические методы создают ответ с нужным статусом:

-  `createSuccess($data)` — со статусом `success`,

-  `createError($errorCollection, $data)` — со статусом `error`,

-  `createDenied($errorCollection, $data)` — со статусом `denied`.

**Пример.** Код создает успешный ответ и ответ с ошибкой. В комментариях — тело ответа:

```php
use Bitrix\Main\Engine\Response\AjaxJson;
use Bitrix\Main\Error;
use Bitrix\Main\ErrorCollection;

$success = AjaxJson::createSuccess(['id' => 2208]);
// {"status":"success","data":{"id":2208},"errors":[]}

$error = AjaxJson::createError(new ErrorCollection([
    new Error('Not found', 'NOT_FOUND'),
]));
// {"status":"error","data":null,"errors":[{"message":"Not found","code":"NOT_FOUND","customData":null}]}
```

#### Component {#response-component}

Класс [Component](https://docs.1c-bitrix.ru/api/classes/Bitrix-Main-Engine-Response-Component.html) выполняет компонент и возвращает его HTML в ответе `AjaxJson`. Конструктор принимает аргументы:

-  `$componentName` — имя компонента, обязательный аргумент,

-  `$componentTemplate` — шаблон компонента, по умолчанию `''`,

-  `$componentParams` — массив параметров компонента, по умолчанию `[]`,

-  `$additionalResponseParams` — массив дополнительных данных для ключа `additionalParams`, по умолчанию `[]`,

-  `$dataKeys` — список ключей `$arResult` для ключа `componentResult`, по умолчанию `[]`.

В действии контроллера тот же ответ создает метод `renderComponentAjax()` — подробнее в разделе [Отрисовать компонент для AJAX](controllers.md#render-component-ajax).

**Пример.** Код формирует ответ с HTML компонента `my.content:iblock.view`:

```php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\Component;

$iblockId = 5; // ID инфоблока, который выводит компонент

$response = new Component(
    'my.content:iblock.view',
    '',
    [
        'IBLOCK_ID' => $iblockId,
    ]
);

Application::getInstance()->end(0, $response);
```

**Пример.** Клиент получит JSON такой структуры. Массивы `css`, `js` и `string` содержат CSS-файлы, JS-файлы и строки, которые подключил компонент:

```json
{
    "status": "success",
    "data": {
        "html": "<div>...</div>",
        "assets": {
            "css": [],
            "js": [],
            "string": ["..."]
        },
        "additionalParams": [],
        "componentResult": []
    },
    "errors": []
}
```

### Файлы и изображения {#files}

Классы файловых ответов отдают файл клиенту для скачивания или показа в браузере. Примеры действий контроллера с этими классами — в разделе [Вернуть файлы](controllers.md#return-files) статьи «Контроллеры».

Метод `setCacheTime($seconds)` классов `File`, `BFile` и `ResizedImage` разрешает браузеру кешировать файл заданное число секунд. По умолчанию время кеширования `0`, и браузер запрашивает файл заново.

Заголовки и cookie, добавленные в объект `File`, `BFile` или `ResizedImage`, клиент не получит. Добавляйте их в ответ текущей страницы `Context::getCurrent()->getResponse()`.

#### File {#response-file}

Класс [File](https://docs.1c-bitrix.ru/api/classes/Bitrix-Main-Engine-Response-File.html) отдает файл с диска для скачивания. Конструктор принимает полный путь к файлу, имя для скачивания и MIME-тип, по умолчанию `application/octet-stream`. Если имя не передано, ответ берет имя файла из пути. Файл должен лежать внутри корня сайта: для файла вне корня клиент получит пустой ответ. Метод `showInline(true)` у ответа `File` результат не меняет — файл с диска браузер всегда скачивает.

**Пример.** Код отдает файл `/upload/export/manual.txt` для скачивания под именем `manual.txt`:

```php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\File;

$response = new File(
    Application::getDocumentRoot() . '/upload/export/manual.txt',
    'manual.txt',
    'text/plain'
);

Application::getInstance()->end(0, $response);
```

#### BFile {#response-bfile}

Класс [BFile](https://docs.1c-bitrix.ru/api/classes/Bitrix-Main-Engine-Response-BFile.html) отдает файл, сохраненный через `CFile`. Ответ создают статические методы:

-  `BFile::createByFileId($fileId, $name)` — по ID файла. Если файла с таким ID нет, метод бросает исключение `\Bitrix\Main\ObjectNotFoundException`,

-  `BFile::createByFileData($file, $name)` — по массиву файла, который вернул `CFile::GetFileArray()`.

Второй аргумент обоих методов задает имя файла для скачивания, по умолчанию — исходное имя файла.

По умолчанию браузер скачивает файл. Метод `showInline(true)` показывает файл в браузере, если это изображение. Файлы других типов браузер скачивает и с этим вызовом.

**Пример.** Код показывает в браузере изображение, сохраненное через `CFile`:

```php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\BFile;

$imageId = 15; // ID изображения, сохраненного через CFile

$response = BFile::createByFileId($imageId);
$response->showInline(true);

Application::getInstance()->end(0, $response);
```

#### ResizedImage {#response-resized-image}

Класс [ResizedImage](https://docs.1c-bitrix.ru/api/classes/Bitrix-Main-Engine-Response-ResizedImage.html) отдает изображение, уменьшенное до заданных ширины и высоты, и показывает его в браузере без вызова `showInline()`. Ответ создают статические методы:

-  `ResizedImage::createByImageId($imageId, $width, $height, $name)` — по ID изображения. Если файла с таким ID нет, метод бросает исключение `\Bitrix\Main\ObjectNotFoundException`,

-  `ResizedImage::createByImageData($imageData, $width, $height, $name)` — по массиву файла, который вернул `CFile::GetFileArray()`.

Необязательный аргумент `$name` задает имя файла, по умолчанию — исходное имя файла.

По умолчанию ответ обрезает изображение точно до заданных ширины и высоты — режим `BX_RESIZE_IMAGE_EXACT`. Чтобы сохранить пропорции, передайте в метод `setResizeType()` константу `BX_RESIZE_IMAGE_PROPORTIONAL`. В этом режиме изображение 800 × 600 при размере 200 × 200 станет 200 × 150.

**Пример.** Код показывает в браузере изображение, уменьшенное до 200 × 200 пикселей с сохранением пропорций:

```php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\ResizedImage;

$imageId = 15; // ID изображения, сохраненного через CFile

$response = ResizedImage::createByImageId($imageId, 200, 200);
$response->setResizeType(BX_RESIZE_IMAGE_PROPORTIONAL);

Application::getInstance()->end(0, $response);
```

#### Zip-архив {#response-zip}

Класс [Zip\Archive](https://docs.1c-bitrix.ru/api/classes/Bitrix-Main-Engine-Response-Zip-Archive.html) отдает zip-архив из файлов сайта. Архив собирает модуль mod_zip веб-сервера nginx. Без mod_zip клиент получит текстовый список файлов вместо архива.

Элементы архива создает класс `Zip\EntryBuilder`. Метод `createFromFileId($fileId, $path)` объекта `EntryBuilder` возвращает элемент архива или `null`, если файла с таким ID нет. Второй аргумент задает путь файла внутри архива, по умолчанию — исходное имя файла.

Если в архив не добавлен ни один файл, клиент не получит архив. Метод `isEmpty()` возвращает `true`, если в архиве нет элементов. Проверьте архив этим методом до отправки.

**Пример.** Код создает архив `archive.zip` с одним файлом и пропускает файл, которого нет. Если архив пустой, клиент получит статус `404 Not Found`, иначе — архив:

```php
use Bitrix\Main\Application;
use Bitrix\Main\HttpResponse;
use Bitrix\Main\Engine\Response\Zip\Archive;
use Bitrix\Main\Engine\Response\Zip\EntryBuilder;

$archive = new Archive('archive.zip');
$fileId = 27; // ID файла, сохраненного через CFile

$entry = (new EntryBuilder())->createFromFileId($fileId);
if ($entry !== null)
{
    $archive->addEntry($entry);
}

if ($archive->isEmpty())
{
    $response = new HttpResponse();
    $response->setStatus('404 Not Found');
    Application::getInstance()->end(0, $response);
}

Application::getInstance()->end(0, $archive);
```

{% note warning "" %}

Класс [Zip\ArchiveEntry](https://docs.1c-bitrix.ru/api/classes/Bitrix-Main-Engine-Response-Zip-ArchiveEntry.html) устарел. Архив по-прежнему принимает его элементы. Для новых архивов создавайте элементы через `Zip\EntryBuilder`.

{% endnote %}

### Перенаправление {#redirect}

Класс [Redirect](https://docs.1c-bitrix.ru/api/classes/Bitrix-Main-Engine-Response-Redirect.html) формирует перенаправление на другой адрес. Ответ по умолчанию получает статус `302 Found`. Другой статус задайте методом `setStatus()`.

При отправке ответ заполняет заголовок `Location`:

-  адрес страницы сайта, например `/auth`, дополняет схемой и доменом текущего запроса,

-  относительный адрес, например `page.php`, отсчитывает от папки текущей страницы,

-  внешний адрес с `http://`, `https://` или `ftp://` проверяет [защитой редиректов](../security/proactive-security.md#redirect-protection), если она включена в модуле Проактивная защита.

Если внешний адрес не прошел проверку, пользователь не попадет на этот адрес. Защита покажет страницу предупреждения или перенаправит на адрес из своих настроек — подробнее в разделе [Защита редиректов от фишинга](../security/proactive-security.md#redirect-protection). Чтобы пропустить проверку для адреса, заданного в коде, передайте `true` вторым аргументом конструктора. Не передавайте `true`, если адрес приходит из параметров запроса.

**Пример.** Код перенаправляет на внешний адрес, заданный в коде, без проверки защитой редиректов:

```php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\Redirect;

$response = new Redirect('https://example.com/', true);

Application::getInstance()->end(0, $response);
```

**Пример.** Код перенаправляет на страницу `/auth` со статусом 302 и отправляет ответ клиенту:

```php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\Redirect;

$response = new Redirect('/auth');

Application::getInstance()->end(0, $response);
```

**Пример.** Код перенаправляет на страницу `/auth` со статусом 301:

```php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\Redirect;

$response = new Redirect('/auth');
$response->setStatus('301 Moved Permanently');

Application::getInstance()->end(0, $response);
```

Метод `redirectTo($url)` объекта `HttpResponse` создает объект `Redirect` и переносит в него заголовки и cookie исходного ответа. Если у исходного ответа задан статус методом `setStatus()`, перенаправление получит этот статус вместо 302.

**Пример.** Код добавляет заголовок в ответ текущей страницы и перенаправляет на `/auth`. Ответ перенаправления содержит добавленный заголовок:

```php
use Bitrix\Main\Application;
use Bitrix\Main\Context;

$response = Context::getCurrent()->getResponse();
$response->addHeader('X-Robots-Tag', 'noindex');

Application::getInstance()->end(0, $response->redirectTo('/auth'));
```

### Преобразование данных {#converter}

Класс [Converter](https://docs.1c-bitrix.ru/api/classes/Bitrix-Main-Engine-Response-Converter.html) конвертирует строки и массивы. Набор преобразований задает битовая маска из констант класса.

| **Константа**    | **Описание**                                                          |
|------------------|-----------------------------------------------------------------------|
| `TO_SNAKE`       | Перевести в snake_case                                                |
| `TO_SNAKE_DIGIT` | Перевести в snake_case и отделить цифры подчеркиванием, например `property109` в `property_109` |
| `TO_CAMEL`       | Перевести snake_case в CamelCase с заглавной первой буквой, например `USER_NAME` в `UserName`. Заглавные буквы внутри слова становятся строчными, например `statusCode` в `Statuscode`. Для camelCase добавьте `LC_FIRST` |
| `TO_UPPER`       | Перевести в верхний регистр                                           |
| `TO_LOWER`       | Перевести в нижний регистр                                            |
| `LC_FIRST`       | Перевести первую букву в нижний регистр                               |
| `UC_FIRST`       | Перевести первую букву в верхний регистр                              |
| `KEYS`           | Применить преобразования к ключам ассоциативного массива              |
| `VALUES`         | Применить преобразования к значениям массива                          |
| `RECURSIVE`      | Выполнить преобразования рекурсивно для массива и вложенных массивов |

Предустановленный формат `Converter::OUTPUT_JSON_FORMAT` объединяет константы `TO_CAMEL`, `LC_FIRST`, `KEYS` и `RECURSIVE`. Он переводит ключи массива и вложенных массивов из snake_case в camelCase, например `USER_NAME` в `userName`.

Методы класса:

-  `__construct($format)` — создает объект с заданной битовой маской преобразований.

-  `process($data)` — применяет преобразования к строке или массиву и возвращает результат того же типа. Пустое значение и значения других типов метод возвращает без изменений.

-  `getFormat()` — возвращает текущую битовую маску.

-  `setFormat($format)` — устанавливает новую битовую маску и возвращает тот же объект.

-  `Converter::toJson()` — создает объект с форматом `OUTPUT_JSON_FORMAT`.

**Пример.** Код преобразует строку в camelCase, ключи массива для JSON-ответа и ключи со значениями в snake_case с отделением цифр. В комментариях — результат:

```php
use Bitrix\Main\Engine\Response\Converter;

// Преобразование строки: первая буква в нижний регистр + camelCase
$converter = new Converter(Converter::LC_FIRST | Converter::TO_CAMEL);
echo $converter->process('la_la_land'); // laLaLand

// Подготовка массива для JSON-ответа
$converter = new Converter(Converter::OUTPUT_JSON_FORMAT);
$result = $converter->process([
    'CATEGORIES' => [
        ['ID' => 1, 'NAME' => 'Foods'],
        ['ID' => 12, 'NAME' => 'Auto'],
    ]
]);
/*
[
    'categories' => [
        ['id' => 1, 'name' => 'Foods'],
        ['id' => 12, 'name' => 'Auto'],
    ],
]
*/

// Комбинация преобразований
$converter = new Converter(
    Converter::TO_SNAKE_DIGIT |
    Converter::KEYS |
    Converter::VALUES |
    Converter::RECURSIVE
);
$result = $converter->process([
    'property109',
    'props' => [
        'element1' => ['property210']
    ]
]);
/*
[
    'property_109',
    'props' => [
        'element_1' => ['property_210']
    ]
]
*/
```

## Связанные материалы

-  [Объект приложения и контекст](./app-and-context.md)
-  [Контроллеры](./controllers.md)
-  [Cookie-файлы](./cookies.md)
-  [XSS](../security/xss.md)
-  [Проактивная защита](../security/proactive-security.md)
