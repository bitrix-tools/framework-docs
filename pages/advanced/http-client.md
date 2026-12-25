---
title: HTTP-клиент
description: 'HTTP-клиент ядра для запросов к внешним сервисам. Настройка параметров, legacy-методы, стандарт PSR-18, асинхронные запросы, прокси и журналирование.'
---

В ядре Bitrix Framework есть встроенный HTTP-клиент, который отправляет запросы к внешним сервисам. Это класс [`\Bitrix\Main\Web\HttpClient`](../api-reference/main/web/http-client/index.md). Он поддерживает два режима работы: упрощенный legacy и стандартный PSR-18.

Используйте legacy-режим, чтобы получить данные с сайта, отправить форму или скачать файл.

Используйте PSR-18, если нужен полный контроль над запросом, совместимость со сторонними библиотеками или доступ к расширенным возможностям клиента, например, асинхронным вызовам.

## Задать параметры HTTP-клиента по умолчанию

Задайте значения по умолчанию в файле `/bitrix/.settings.php`, в разделе `http_client_options`, ключ `value`, чтобы не передавать параметры при каждом создании клиента.

Клиент [`HttpClient`](../api-reference/main/web/http-client/index.md) принимает следующие параметры. Параметры со знаком `*` действуют только в legacy-методах, остальные — и в legacy-методах, и в PSR-18.

В файл `.settings.php` можно передать те же параметры, что и в конструктор класса `HttpClient`. Параметры, переданные в конструктор, важнее значений из `.settings.php`.

| Параметр | Тип | Описание |
|---|---|---|
| `redirect`* | bool | Переходить по редиректам. По умолчанию `true` |
| `redirectMax`* | int | Максимальное число переходов по редиректам, по умолчанию `5`. Учитывается, только если задан `redirect` |
| `waitResponse` | bool | Ожидать тело ответа. Значение `false` закрывает соединение после чтения заголовков, и legacy-методы не переходят по редиректам. По умолчанию `true` |
| `socketTimeout` | int | Таймаут установки соединения в секундах. По умолчанию `30` |
| `streamTimeout` | int | Таймаут ожидания данных в секундах. Если параметр не задан ни в конструкторе, ни в `.settings.php`, действует `60` при `waitResponse => true` и `1` при `waitResponse => false`. Значение `0` отключает таймаут |
| `compress` | bool | Принимать сжатый ответ. Тело с заголовком `Content-Encoding: gzip` клиент распаковывает независимо от параметра. По умолчанию `false` |
| `version`* | string | Версия протокола HTTP, `1.0` или `1.1`. По умолчанию `1.1` |
| `charset` | string | Кодировка тела POST-запроса. Клиент добавляет ее к заголовку `Content-Type`, если заголовок не задан вручную. По умолчанию не задана |
| `useCurl` | bool | Использовать cURL вместо сокетов. Без расширения cURL клиент работает через сокеты. По умолчанию `false` |
| `curlLogFile` | string | Абсолютный путь к файлу отладочного лога cURL. По умолчанию не задан, лог не пишется |
| `proxyHost` | string | Хост прокси без `http://`. По умолчанию не задан, клиент работает без прокси |
| `proxyPort` | int | Порт прокси, по умолчанию `80` |
| `proxyUser` | string | Имя пользователя прокси. По умолчанию не задано |
| `proxyPassword` | string | Пароль прокси. По умолчанию не задан |
| `disableSslVerification` | bool | Отключить проверку SSL-сертификата. Отключение срабатывает, только если передано значение `true`. По умолчанию `false` |
| `privateIp` | bool | Разрешить запросы к частным IP-адресам. По умолчанию `true` |
| `bodyLengthMax` | int | Максимальный размер тела ответа в байтах. При превышении клиент прерывает чтение с исключением `NetworkException`, legacy-метод возвращает `false`. Значение `0` снимает ограничение. По умолчанию `0` |
| `debugLevel` | int | Уровень детализации отладки, константы `\Bitrix\Main\Web\HttpDebug`. По умолчанию `HttpDebug::DEFAULT`. Действует, только если клиенту передан логгер методом `setLogger()`. Для логгера из настроек уровень задается в замыкании через `$debug->setDebugLevel()`, см. [Настроить журналирование запросов](#logging) |
| `headers`* | array | Заголовки по умолчанию в формате `имя => значение` |
| `cookies`* | array | Cookies по умолчанию в формате `имя => значение` |
| `sendEvents` | bool | Отправлять событие `OnHttpClientBuildRequest`. По умолчанию `true` |
| `responseBuilder` | `\Bitrix\Main\Web\Http\ResponseBuilderInterface` | Сборщик объекта ответа. По умолчанию `\Bitrix\Main\Web\Http\ResponseBuilder` |

Для параметра `debugLevel` используйте константы `\Bitrix\Main\Web\HttpDebug`:

-  `HttpDebug::REQUEST_HEADERS` — заголовки запроса,

-  `HttpDebug::REQUEST_BODY` — тело запроса,

-  `HttpDebug::REQUEST` — заголовки и тело запроса,

-  `HttpDebug::RESPONSE_HEADERS` — заголовки ответа,

-  `HttpDebug::RESPONSE_BODY` — тело ответа,

-  `HttpDebug::RESPONSE` — заголовки и тело ответа,

-  `HttpDebug::CONNECT` — установка соединения,

-  `HttpDebug::DIAGNOSTICS` — время этапов запроса,

-  `HttpDebug::BACKTRACE` — стек вызовов,

-  `HttpDebug::ALL` — все уровни,

-  `HttpDebug::DEFAULT` — уровень по умолчанию, объединяет `BACKTRACE`, `CONNECT`, `REQUEST_HEADERS` и `RESPONSE_HEADERS`.

Параметр `privateIp` по умолчанию разрешает запросы к внутренним ресурсам. Если URL получен из пользовательского ввода, перед отправкой запроса вызовите `setPrivateIp(false)`, чтобы запретить доступ к частным адресам и снизить риск SSRF-атаки. Подробнее о защите читайте в статье [CSRF и SSRF](../security/csrf-ssrf.md).

Пример настройки:

```php
return [
    // ...
    'http_client_options' => [
        'value' => [
            'redirect' => true,
            'redirectMax' => 10,
            'version' => '1.1',
            'socketTimeout' => 20,
            'streamTimeout' => 20,
            'useCurl' => true,
        ],
        'readonly' => false,
    ],
    // ...
];
```

Проверить текущие настройки можно с помощью метода [`Configuration::getValue()`](../api-reference/main/config/configuration/get-value.md).

```php
use Bitrix\Main\Config\Configuration;

print_r(Configuration::getValue('http_client_options'));
```

## Legacy-режим

Legacy-режим использует готовые методы: `get()`, `post()`, `download()` и другие. Эти методы упрощают работу с HTTP — не нужно вручную собирать запрос и обрабатывать потоки. Достаточно вызвать один метод с нужными параметрами.

Клиент автоматически добавляет недостающие заголовки: `Host`, `Connection: close`, `Accept: */*`, `Accept-Language: en` и другие. Явно указывать их необязательно.

### Выполнить GET-запрос {#get-request}

Передайте URL в метод `get()`. Метод вернет тело ответа или `false`, если запрос не выполнен: адрес неверный, произошла сетевая ошибка или превышено число редиректов.

Ответ с кодом `4xx` или `5xx` не считается ошибкой: метод вернет тело страницы ошибки как обычный результат. Поэтому, кроме `false`, проверяйте код ответа методом `getStatus()`.

```php
use Bitrix\Main\Web\HttpClient;

$http = new HttpClient([
    'compress' => true,
    'headers' => [
        'User-Agent' => 'bitrix',
    ],
]);

$result = $http->get('https://1c-bitrix.ru/');

if ($result === false)
{
    // запрос не выполнен
    var_dump($http->getError());
}
elseif ($http->getStatus() !== 200)
{
    // сервер ответил, но с другим кодом
    var_dump($http->getStatus());
}
else
{
    var_dump($http->getHeaders());
    var_dump($result);
}
```

Клиент сам переходит по заголовку `Location`, пока число переходов не превысит `redirectMax`. Код ответа он не проверяет: если API ответит на `POST` кодом `201` с заголовком `Location`, клиент повторит `POST` на новый адрес. При кодах `302` и `303` повторный запрос отправляется методом `GET`, но тело исходного запроса клиент сохраняет. Заголовки из `setHeader()` и `setCookies()`, кроме `Host`, тоже уходят на новый адрес, даже если это другой хост. Если повторять запрос или передавать эти данные нельзя, отключите редиректы параметром `redirect => false`. Тело с заголовком `Content-Encoding: gzip` клиент распаковывает независимо от опции `compress`.

Если метод вернул `false`, причину смотрите в `getError()`. Метод возвращает массив вида `код => сообщение`, например `['NETWORK' => '...']`. Код `REDIRECT` означает, что клиент превысил число переходов `redirectMax`, код `PRIVATE_IP` — что при `privateIp => false` адрес указывает на частную сеть или домен не найден в DNS, код `URI_PUNICODE` — что домен не удалось преобразовать в Punycode. Другие коды описаны на странице метода [`getError()`](../api-reference/main/web/http-client/get-error.md).

Статус последнего ответа возвращает `getStatus()`. Если клиент еще не получал ответов, метод вернет `0`. После неудачного запроса на том же объекте метод вернет код предыдущего ответа, поэтому сначала проверяйте результат на `false`. Заголовки ответа возвращает `getHeaders()`.

### Скачать файл

Передайте URL файла и абсолютный путь к месту сохранения. По умолчанию используется метод GET. Метод вернет `true` только при коде ответа `2xx`.

```php
use Bitrix\Main\Web\HttpClient;

$httpClient = new HttpClient();
$isDownloaded = $httpClient->download(
    'https://www.1c-bitrix.ru/robots.txt',
    $_SERVER['DOCUMENT_ROOT'] . '/upload/my.txt'
);

if (!$isDownloaded)
{
    var_dump($httpClient->getStatus());
    var_dump($httpClient->getError());
}
```

После `download()` не используйте этот же объект для других запросов: он сохраняет ссылку на закрытый файл. Для следующего запроса создайте новый клиент.

Метод `download()` принимает URL, путь к файлу, HTTP-метод и тело запроса. Например, файл можно скачать POST-запросом с параметрами: `$httpClient->download($url, $path, \Bitrix\Main\Web\Http\Method::POST, ['x' => 1]);`

### Отправить данные формы

Данные формы передайте в виде ассоциативного массива вторым аргументом в метод `post()`. Клиент преобразует массив в строку формата `ключ1=значение1&ключ2=значение2` и установит заголовок `Content-Type: application/x-www-form-urlencoded`. Если задан параметр `charset`, клиент добавит кодировку в этот заголовок. Для других методов заголовок не устанавливается — передайте его через `setHeader()`. Запросы `PUT`, `PATCH` и `DELETE` отправляйте методом [`query()`](../api-reference/main/web/http-client/query.md): он принимает HTTP-метод, URL и тело запроса, а тело ответа возвращает [`getResult()`](../api-reference/main/web/http-client/get-result.md).

Заголовки из `setHeader()` и cookies из `setCookies()` клиент сохраняет и отправляет во всех следующих запросах этого объекта. Чтобы сбросить заголовки, вызовите `clearHeaders()` или создайте новый клиент.

Метод `post()`, как и `get()`, возвращает тело ответа строкой или `false`, если запрос не выполнен. Ответы `4xx` и `5xx` тоже приходят как обычное тело. Статус и ошибку смотрите через `getStatus()` и `getError()`, как в разделе [Выполнить GET-запрос](#get-request).

```php
use Bitrix\Main\Web\HttpClient;

$httpClient = new HttpClient();
$result = $httpClient->post('http://www.example.ru/form', ['x' => 1, 'y' => 2]);

if ($result === false)
{
    var_dump($httpClient->getError());
}
else
{
    var_dump($httpClient->getStatus());
}
```

### Отправить JSON-данные методом POST

Для отправки JSON укажите заголовок `Content-Type: application/json` и передайте тело как JSON-строку.

```php
use Bitrix\Main\Web\HttpClient;

$httpClient = new HttpClient();
$httpClient->setHeader('Content-Type', 'application/json');
$result = $httpClient->post(
    'http://www.example.ru',
    json_encode(['x' => 1])
);
```

Проверьте `$result` и код ответа так же, как в разделе [Выполнить GET-запрос](#get-request).

### Выполнить запрос с авторизацией по cookies

Сначала выполните запрос методом `query()` и получите cookies ответа методом `getCookies()->toArray()`. Затем передайте их в следующий запрос методом `setCookies()`. Это полезно при работе с сайтами, требующими сессию.

Метод `getCookies()` возвращает cookies только последнего ответа. Если страница входа отвечает редиректом, клиент перейдет по нему, а cookies первого ответа потеряются. Чтобы получить их, отключите редиректы параметром `redirect`.

```php
use Bitrix\Main\Web\HttpClient;

$url = 'http://www.example.ru';
$url2 = 'http://www.example.ru/form_request';
$post = 'val1=true&val2=false';

// без перехода по редиректу getCookies() вернет cookies страницы входа
$httpClient = new HttpClient(['redirect' => false]);
if (!$httpClient->query('GET', $url))
{
    throw new \RuntimeException(implode('; ', $httpClient->getError()));
}
$cookie = $httpClient->getCookies()->toArray();

$httpClient->setHeader('Content-Type', 'application/x-www-form-urlencoded');
$httpClient->setCookies($cookie);
// если ответ на форму тоже нужно получить после редиректа, включите переходы снова
$httpClient->setRedirect(true);
$result = $httpClient->post($url2, $post);
```

### Условное чтение тела ответа

С версии 23.300.0 главного модуля можно динамически управлять чтением тела ответа вместо использования параметра `waitResponse`.

1. Укажите callback-функцию в методе `shouldFetchBody()`. Функция получит объект ответа с заголовками и исходный запрос.

2. Верните `true`, чтобы прочитать тело, или `false` — чтобы прервать соединение после получения заголовков.

```php
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Http\Response;

$http = new HttpClient();

$http->shouldFetchBody(function (Response $response) {
    return ($response->getHeadersCollection()->getContentType() === 'text/html');
});

$result = $http->get('https://www.1c-bitrix.ru/');
var_dump($result);
```

Callback-функция получает объект ответа [`\Bitrix\Main\Web\Http\Response`](../api-reference/main/web/http/response/index.md) и исходный запрос. Если функция вернет `false`, клиент закроет соединение после заголовков, а `get()` вернет пустую строку.

## Стандарт PSR-18

PSR-18 — это стандарт PHP-FIG для HTTP-клиентов. Он определяет единый способ отправки запросов и обработки ответов.

Интерфейс `\Psr\Http\Client\ClientInterface` содержит один метод для отправки HTTP-запроса:

```php
interface ClientInterface
{
    public function sendRequest(RequestInterface $request): ResponseInterface;
}
```

Чтобы отправить запрос, создайте объект запроса `RequestInterface` и передайте его в метод `sendRequest()` объекта `HttpClient`: этот класс реализует `ClientInterface`. Клиент вернет объект ответа `ResponseInterface`.

Исключение `sendRequest()` выбрасывает, только если запрос не выполнен. Ответ с кодом `4xx` или `5xx` приходит как обычный результат, поэтому проверяйте код методом `getStatusCode()`.

В ядре Bitrix Framework реализованы все необходимые компоненты стандарта PSR-7 и PSR-18:

-  [`\Bitrix\Main\Web\Uri`](../api-reference/main/web/uri/index.md) — унифицированный идентификатор ресурса,

-  [`\Bitrix\Main\Web\Http\Request`](../api-reference/main/web/http/request/index.md) — запрос,

-  [`\Bitrix\Main\Web\Http\Response`](../api-reference/main/web/http/response/index.md) — ответ,

-  [`\Bitrix\Main\Web\Http\Stream`](../api-reference/main/web/http/stream/index.md) — тело запроса или ответа,

-  [`\Bitrix\Main\Web\Http\ClientException`](../api-reference/main/exceptions/index.md#http) — общее исключение клиента,

-  `\Bitrix\Main\Web\Http\RequestException` — ошибка при обработке запроса,

-  `\Bitrix\Main\Web\Http\NetworkException` — сетевая ошибка, например, таймаут или недоступность хоста.

Эти классы можно использовать для построения запросов любой сложности. Клиент дополняет запрос служебными заголовками так же, как в legacy-режиме, и преобразует кириллический домен в Punycode. Заголовки из `setHeader()` и `setCookies()` в запрос не попадают: передайте их в объект `Request`.

### Отправить POST-запрос с данными формы

1. Создайте объект URI с полным URI конечной точки: протокол, хост и путь к скрипту.

2. Подготовьте данные формы в виде ассоциативного массива.

3. Преобразуйте массив в строку и запишите ее в поток `Stream`.

4. Соберите объект запроса `Request` с методом `POST`, URI, заголовками и телом. Если для POST-запроса не задан `Content-Type`, клиент сам добавит `application/x-www-form-urlencoded`. Для данных другого формата, например JSON, задайте заголовок явно.

5. Передайте запрос в метод `sendRequest()`.

6. Обработайте ответ или исключение при ошибке.

```php
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Uri;
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Http\Method;
use Bitrix\Main\Web\Http\Stream;
use Bitrix\Main\Web\Http\ClientException;

$http = new HttpClient([
    'compress' => true,
]);

$data = [
    'k1' => 'v1',
    'k2' => 'v2',
];

$uri = new Uri('https://www.example.ru/form');

$body = new Stream('php://temp', 'r+');
$body->write(http_build_query($data, '', '&'));

$request = new Request(Method::POST, $uri, [], $body);

try
{
    $response = $http->sendRequest($request);

    var_dump($response->getStatusCode());
    var_dump($response->getHeaders());
    var_dump((string)$response->getBody());
}
catch (ClientException $e)
{
    var_dump($e->getMessage());
}
```

### Отправить файл методом POST

Чтобы отправить файл на сервер, выполните пять действий.

1. Откройте файл как ресурс с помощью `fopen()`.

2. Соберите тело запроса через `MultipartStream`. Массив данных содержит обычные поля, а для файла — элемент с ключом `resource` и необязательными `filename` и `contentType`. Если `filename` не задан, именем файла станет имя поля. Вместо `resource` можно передать содержимое файла строкой в ключе `content`. Любой массив в данных `MultipartStream` считает файлом: если в нем нет ни `resource`, ни `content`, конструктор выбросит `\Bitrix\Main\ArgumentException`.

3. Укажите заголовок `Content-Type: multipart/form-data` и границу из метода `getBoundary()`.

4. Создайте объект запроса и передайте его в `sendRequest()`.

5. Закройте файловый дескриптор. `MultipartStream` читает ресурс при создании, поэтому закрывать файл можно до отправки.

В legacy-режиме формат включается третьим аргументом метода `post()`: `$httpClient->post($url, $data, true)`. Клиент сам добавит заголовок с границей. При неверных данных метод вернет `false`, а `getError()` — ошибку с кодом `MULTIPART`. Заголовок сохраняется в клиенте, поэтому перед следующим обычным `post()` вызовите `clearHeaders()` или создайте новый клиент.

```php
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Uri;
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Http\Method;
use Bitrix\Main\Web\Http\MultipartStream;
use Bitrix\Main\Web\Http\ClientException;

$http = new HttpClient([
    'compress' => true,
]);

// Открываем файл для чтения
$res = fopen('/home/bitrix/www/upload/photo.jpg', 'r');
if ($res === false)
{
    throw new \RuntimeException('Не удалось открыть файл');
}

$data = [
    'k1' => 'v1',
    'k2' => 'v2',
    'k3' => [
        'resource' => $res,         // ссылка на открытый файл
        'filename' => 'pic.jpg',    // имя файла, которое увидит сервер
        'contentType' => 'image/jpeg',
    ],
];

$uri = new Uri('https://www.example.ru/upload');

// MultipartStream автоматически сформирует тело запроса
$body = new MultipartStream($data);

// Указываем Content-Type с boundary, который сгенерировал MultipartStream
$headers = [
    'User-Agent' => 'bitrix',
    'Content-Type' => 'multipart/form-data; boundary=' . $body->getBoundary(),
];

$request = new Request(Method::POST, $uri, $headers, $body);

// Закрываем файл после использования
fclose($res);

try
{
    $response = $http->sendRequest($request);

    var_dump($response->getStatusCode());
    var_dump($response->getHeaders());
    var_dump((string)$response->getBody());
}
catch (ClientException $e)
{
    var_dump($e->getMessage());
}
```

### Обработать редиректы вручную {#manual-redirects}

Когда сервер отвечает кодом `3xx` с заголовком `Location`, он указывает новый адрес. В режиме PSR-18 клиент не переходит по нему: он возвращает ответ с кодом и заголовком `Location`.

Чтобы перейти по новому адресу, проверьте код ответа и наличие заголовка `Location` и отправьте новый запрос с обновленным URI. Повторяйте этот шаг, пока сервер не вернет окончательный ответ. Ограничьте число переходов, чтобы не зациклиться: сервер может возвращать редирект на тот же адрес.

Адрес в `Location` бывает относительным. Приведите его к абсолютному виду методом `resolveRelativeUri()`. Метод дополняет объект недостающими частями базового URI и возвращает этот же объект, поэтому вызывайте его на новом объекте `Uri`, созданном из заголовка `Location`. Ограничения методов описаны на страницах [`resolveRelativeUri()`](../api-reference/main/web/uri/resolve-relative-uri.md) и [`withUri()`](../api-reference/main/web/http/request/with-uri.md).

Пример рассчитан на метод `GET`. Если исходный запрос — `POST`, при кодах `302` и `303` соберите новый запрос с методом `GET` и без тела.

```php
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Uri;
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Http\Method;
use Bitrix\Main\Web\Http\ClientException;

$http = new HttpClient([
    'compress' => true,
]);

$uri = new Uri('http://1c-bitrix.ru/');
$request = new Request(Method::GET, $uri);

$redirects = 0;
$maxRedirects = 5;
$redirectCodes = [301, 302, 303, 307, 308];

try
{
    while (true)
    {
        $response = $http->sendRequest($request);

        if (
            !in_array($response->getStatusCode(), $redirectCodes, true)
            || !$response->hasHeader('Location')
        )
        {
            break;
        }

        if ($redirects >= $maxRedirects)
        {
            throw new \RuntimeException('Слишком много редиректов');
        }

        $location = $response->getHeader('Location')[0];
        $nextUri = (new Uri($location))->resolveRelativeUri($request->getUri());
        $request = $request->withUri($nextUri);
        $redirects++;
    }

    var_dump($response->getStatusCode());
    var_dump((string)$response->getBody());
}
catch (ClientException | \RuntimeException $e)
{
    var_dump($e->getMessage());
}
```

## Асинхронные запросы

Обычные HTTP-запросы выполняются синхронно и последовательно: клиент отправляет первый запрос, ждет ответ, затем отправляет следующий и так далее. Общее время складывается из всех задержек.

Асинхронные запросы клиент сначала собирает в очередь, а затем выполняет вместе — при вызове `wait()` или в фоновом задании после ответа страницы. Клиент не ждет ответ от первого сервера, а сразу отправляет следующий запрос. Это сокращает общее время выполнения, особенно при работе с медленными внешними сервисами.

Для асинхронных запросов используйте метод `sendAsyncRequest()`. Он добавляет запрос в очередь и возвращает объект [Promise](../api-reference/main/web/http/promise/index.md) — контейнер для отложенного результата.

Объект `Promise` — это внутренний инструмент Bitrix Framework. Он не связан со стандартами PSR и существует только в контексте [`HttpClient`](../api-reference/main/web/http-client/index.md). Объект поддерживает стандартный интерфейс `\Http\Promise\Promise`.

Метод `sendAsyncRequest()` сразу выбрасывает исключение `\Bitrix\Main\Web\Http\RequestException`, если запрос не прошел проверку — например, при неподдерживаемой схеме URI или, если задан `privateIp => false`, при адресе в частной сети. Если адреса приходят из внешних данных, вызывайте метод внутри `try`. По редиректам он не переходит — [обработайте их вручную](#manual-redirects). Сетевые ошибки приходят позже, при вызове `wait()`:

-  `wait()` на клиенте выбрасывает исключение первого запроса, который завершился ошибкой, и остальные ответы этого вызова уже не вернет.

-  `wait()` на объекте `Promise` выбрасывает исключение только своего запроса, поэтому при обработке по одному `Promise` остальные ответы можно получить.

### Получить ответы без контроля порядка {#async-any-order}

Добавьте все запросы в очередь с помощью `sendAsyncRequest()`. Затем вызовите метод `wait()`. Он выполнит все запросы из очереди и вернет ответы в порядке их получения — самый быстрый ответ окажется первым. Ключи массива ответов — идентификаторы объектов `Promise`, а не порядковые номера.

Этот способ подходит, если порядок ответов не важен.

```php
use Bitrix\Main\Web\HttpClient;
use Bitrix\Main\Web\Uri;
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Http\Method;
use Bitrix\Main\Web\Http\ClientException;

$http = new HttpClient();

$urls = [
    'http://www.example.ru/images/t/top1.jpg',
    'https://www.1c-bitrix.ru/',
];

foreach ($urls as $url)
{
    $request = new Request(Method::GET, new Uri($url));
    $http->sendAsyncRequest($request);
}

try
{
    foreach ($http->wait() as $response)
    {
        var_dump($response->getStatusCode());
    }
}
catch (ClientException $e)
{
    var_dump($e->getMessage());
}
```

### Сохранить порядок запросов с помощью объектов Promise

Чтобы сохранить соответствие между исходным списком URL и результатами, сохраните объекты `Promise` в массив и обработайте их по порядку. Пример продолжает код из раздела [Получить ответы без контроля порядка](#async-any-order): импорты, `$http` и `$urls` определены там.

Каждый вызов `wait()` на объекте `Promise` возвращает ответ того запроса, который создал этот `Promise`. В результате первый URL в списке всегда соответствует первому результату. Исходный запрос возвращает метод `getRequest()` объекта `Promise`.

```php
$promises = [];

foreach ($urls as $url)
{
    $request = new Request(Method::GET, new Uri($url));
    $promises[] = $http->sendAsyncRequest($request);
}

foreach ($promises as $promise)
{
    try
    {
        $response = $promise->wait();
        var_dump($promise->getRequest()->getUri()->getHost());
        var_dump($response->getStatusCode());
    }
    catch (ClientException $e)
    {
        var_dump($e->getMessage());
    }
}
```

### Отреагировать на результаты через callback-функции

Назначьте callback-функцию, чтобы обработать ответ сразу после его получения. Для этого используйте метод `then()` объекта `Promise`.

Первая callback-функция получает успешный ответ. Если она вернет объект `ResponseInterface`, он заменит ответ этого `Promise`.

Вторая callback-функция получает исключение `\Bitrix\Main\Web\Http\ClientException`. Она должна вернуть его или другое исключение `ClientException` либо выбросить `ClientException`: результат функции станет ошибкой этого `Promise`. Если функция ничего не вернет, следующий вызов `wait()` завершится ошибкой PHP. Вторую функцию можно не указывать, если обработка ошибок не требуется.

Пример продолжает код из раздела [Получить ответы без контроля порядка](#async-any-order).

Метод `then()` возвращает новый объект `Promise`, который не попадает в очередь клиента. Не вызывайте у него `wait()` и не стройте цепочку `then()->then()`: используйте исходный объект. Несколько вызовов `then()` на одном объекте добавляют несколько обработчиков. Callback-функции вызываются, когда очередь обрабатывает запросы. Чтобы результат попал в вывод страницы, вызовите `$http->wait()`, как в примере.

Пример пишет ошибки в лог функцией `AddMessage2Log()`. Она сохраняет сообщения в файл из константы `LOG_FILENAME`. Если константа не задана, функция ничего не запишет и не сообщит об этом. Задайте константу в общем [файле `init.php`](../framework/request-lifecycle.md#init-php) проекта и укажите абсолютный путь за пределами корня сайта, например `define('LOG_FILENAME', '/var/log/php/bitrix.log');`. Каталог должен быть доступен PHP на запись.

```php
foreach ($urls as $url)
{
    $request = new Request(Method::GET, new Uri($url));
    $promise = $http->sendAsyncRequest($request);

    $promise->then(function ($response) use ($promise) {
        var_dump($promise->getRequest()->getUri()->getHost());
        var_dump($response->getStatusCode());
        return $response;
    }, function (ClientException $exception) {
        AddMessage2Log($exception->getMessage());
        return $exception;
    });
}

try
{
    // без вызова результаты callback-функций не попадут в вывод страницы
    $http->wait();
}
catch (ClientException $e)
{
    // ошибка уже записана в лог второй callback-функцией
}
```

Если не вызвать `$http->wait()`, очередь запросов выполнится в фоновом задании ядра после отправки ответа страницы. Это ускоряет отдачу страницы пользователю. Используйте такой подход, когда результаты не нужно показывать — например, при отправке уведомлений. В этом случае пишите результат в лог через `AddMessage2Log()` вместо `var_dump()`.

## Настроить прокси

Если запросы к внешним сервисам нужно отправлять через прокси-сервер, при создании клиента укажите хост и порт прокси. Для аутентификации добавьте логин и пароль.

```php
use Bitrix\Main\Web\HttpClient;

$http = new HttpClient([
    'proxyHost' => 'proxy.example.ru',
    'proxyPort' => 8080,
    'proxyUser' => 'user',
    'proxyPassword' => 'password',
]);
```

Способ обращения к прокси зависит от схемы адреса.

Для схемы `http://` клиент делает запрос через прокси с указанием полного URI вида:

```
GET http://www.1c-bitrix.ru/ HTTP/1.1
```

Для схемы `https://` клиент использует метод `CONNECT` к прокси. После установления туннеля к хосту сокет переключается в защищенный режим и обмен с хостом происходит обычным образом:

```
CONNECT www.1c-bitrix.ru:443 HTTP/1.1
```

Следует иметь в виду, что прокси-серверы могут быть довольно ограниченными. Бесперебойная работа не гарантируется. Попробуйте cURL — у него более развитая поддержка прокси.

## Использовать cURL

По умолчанию клиент работает через PHP-сокеты. Если в PHP установлено расширение cURL, включите его параметром `useCurl => true` в конструкторе или в настройках по умолчанию. Без расширения клиент продолжит работу через сокеты, даже если параметр включен.

Скорость зависит от окружения и нагрузки. При множественных и асинхронных запросах cURL может работать быстрее сокетов.

```php
use Bitrix\Main\Web\HttpClient;

$http = new HttpClient([
    'useCurl' => true,
    'curlLogFile' => '/var/log/php/curl.log',
]);
```

Параметр `curlLogFile` указывает путь к файлу, в который система записывает отладочные сообщения cURL. Это помогает диагностировать ошибки подключения. В лог попадают заголовки запросов, в том числе авторизации, поэтому [храните его за пределами корня сайта](#logging).

## Настроить запросы через события

Событие `OnHttpClientBuildRequest` доступно с версии 23.800.0 главного модуля. Оно срабатывает перед каждым запросом, который отправляет [`HttpClient`](../api-reference/main/web/http-client/index.md) в рамках одного скрипта — после создания объекта запроса, но до его отправки.

Событие позволяет настроить параметры клиента и изменить объект запроса. Объекты PSR-7 являются неизменяемыми (`immutable`), поэтому выполняйте изменения через методы `with*`. Они создают новую копию объекта с обновленными данными.

Изменения клиента в обработчике действуют на параметры соединения текущего запроса — прокси, таймауты, проверку SSL — и сохраняются для следующих запросов этого клиента. Заголовки, которые клиент уже добавил по своим параметрам, например `Accept-Encoding`, `Proxy-Authorization` и `Content-Type`, меняйте в объекте запроса через `withHeader()` или `withoutHeader()`. Если заменяете тело запроса через `withBody()`, задайте и новый `Content-Length`: клиент посчитал его до события.

Не включайте в обработчике защиту от SSRF методом `setPrivateIp(false)`: адрес текущего запроса клиент проверил до события. Вызывайте метод до запроса или задайте `privateIp => false` в настройках по умолчанию.

{% note info "" %}

Событие работает только при включенной опции `sendEvents`. По умолчанию она установлена в `true`.

{% endnote %}

Чтобы использовать событие, выполните четыре действия.

1. Зарегистрируйте обработчик.

2. Получите в обработчике клиент методом `$event->getClient()` и запрос методом `$event->getRequest()`. Обработчик получает объект события [\Bitrix\Main\Web\Http\RequestEvent](../api-reference/main/web/http/request-event/index.md).

3. Создайте новый объект запроса с нужными изменениями.

4. Оберните новый запрос в объект [\Bitrix\Main\Web\Http\RequestEventResult](../api-reference/main/web/http/request-event-result/index.md) и передайте его в `$event->addResult()`. Если обработчиков несколько, каждый получает исходный запрос, а клиент отправит запрос из последнего результата.

Обработчик регистрируйте при инициализации проекта, например в файле `/local/php_interface/init.php`. Если в проекте уже используется `/bitrix/php_interface/init.php`, добавьте код туда: ядро подключает [только один из этих файлов](../framework/request-lifecycle.md#init-php), и новый файл в `/local/` отключит существующий.

В примере обработчик отключает прокси методом [`setProxy()`](../api-reference/main/web/http-client/set-proxy.md). Метод принимает хост, порт, имя пользователя и пароль, обязателен только хост. Пустая строка вместо хоста отключает прокси.

```php
\Bitrix\Main\EventManager::getInstance()->addEventHandler(
    'main',
    'OnHttpClientBuildRequest',
    'MyOnHttpClientBuildRequest'
);

function MyOnHttpClientBuildRequest(\Bitrix\Main\Web\Http\RequestEvent $event)
{
    $client = $event->getClient();
    // отключить прокси для текущего и следующих запросов этого клиента
    $client->setProxy('');

    $request = $event->getRequest();
    // заголовок авторизации на прокси уже в запросе — уберите его
    $request = $request->withoutHeader('Proxy-Authorization');
    $request = $request->withHeader('MyHeader', 'MyValue');

    $result = new \Bitrix\Main\Web\Http\RequestEventResult($request);
    $event->addResult($result);
}
```

## Настроить журналирование запросов {#logging}

Клиент поддерживает стандарт PSR-3 и пишет сообщения в логгер с идентификатором `main.HttpClient`.

Замыкание `constructor` размещайте в файле `/bitrix/.settings_extra.php`. Этот файл не перезаписывается при сохранении настроек через административную панель или API. Секция `loggers` из этого файла полностью заменяет одноименную секцию `.settings.php`, поэтому перенесите в нее и остальные логгеры проекта.

Фабрика логгеров передает в замыкание два аргумента: обработчик `\Bitrix\Main\Web\Http\DebugInterface`, который управляет уровнем отладки, и текущий запрос `\Psr\Http\Message\RequestInterface`.

{% note tip "" %}

Подробную информацию читайте в статье [Логгеры](./logger.md).

{% endnote %}

{% note warning "" %}

Храните логи за пределами корня сайта, иначе их можно скачать по HTTP. В лог попадают заголовки авторизации и cookies, а на уровне `HttpDebug::ALL` — еще и тела запросов и ответов. В примерах используется каталог `/var/log/php`. Создайте его и дайте права на запись пользователю, от имени которого работает PHP.

{% endnote %}

### Записать каждый запрос в отдельный файл

Используйте уникальный идентификатор в имени файла, например `uniqid()`. Так каждый запрос получит отдельный файл.

```php
return [
    'loggers' => [
        'value' => [
            'main.HttpClient' => [
                'constructor' => function (\Bitrix\Main\Web\Http\DebugInterface $debug, \Psr\Http\Message\RequestInterface $request) {
                    $debug->setDebugLevel(\Bitrix\Main\Web\HttpDebug::ALL);
                    return new \Bitrix\Main\Diag\FileLogger('/var/log/php/httplog_' . uniqid() . '.log');
                },
                'level' => \Psr\Log\LogLevel::DEBUG,
            ],
        ],
        'readonly' => true,
    ],
];
```

### Записать только URL внешних обращений

Используйте кастомный форматтер, чтобы зафиксировать факт обращения к внешнему ресурсу. Он запишет только URL запроса и текущий URI страницы. При ошибке запроса или работе через прокси один URL может записаться несколько раз. Если в параметрах URL передаются токены, они тоже попадут в лог.

```php
return [
    'loggers' => [
        'value' => [
            'main.HttpClient' => [
                'constructor' => function (\Bitrix\Main\Web\Http\DebugInterface $debug, \Psr\Http\Message\RequestInterface $request) {
                    $debug->setDebugLevel(\Bitrix\Main\Web\HttpDebug::REQUEST_HEADERS);

                    $logger = new \Bitrix\Main\Diag\FileLogger('/var/log/php/http.log');

                    $logger->setFormatter(
                        new class($request) implements \Bitrix\Main\Diag\LogFormatterInterface
                        {
                            public function __construct(public \Psr\Http\Message\RequestInterface $request) {}

                            public function format($message, array $context = []): string
                            {
                                // Игнорировать запросы push-сервера
                                if ($this->request->getUri()->getPort() === 1337)
                                {
                                    return '';
                                }

                                // в консоли и агентах на cron REQUEST_URI не задан
                                return $this->request->getUri() . " \t" . ($_SERVER['REQUEST_URI'] ?? '') . "\n";
                            }
                        }
                    );

                    return $logger;
                },
                'level' => \Psr\Log\LogLevel::DEBUG,
            ],
        ],
        'readonly' => true,
    ],
];
```
