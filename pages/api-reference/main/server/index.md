---
title: Server — данные сервера
description: Класс Bitrix\Main\Server хранит данные массива $_SERVER текущего запроса и возвращает частые значения — корневой каталог, хост, адрес и метод запроса.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Server` хранит данные массива `$_SERVER` и возвращает частые значения — корневой каталог сайта, хост, адрес и метод запроса, IP-адреса. Используйте его вместо прямого обращения к `$_SERVER` в коде на D7.

Метод [Context::getServer](../context/get-server.md) возвращает объект сервера текущего запроса:

```php
$server = \Bitrix\Main\Context::getCurrent()->getServer();
```

Метод [Request::getServer](../request/get-server.md) возвращает тот же объект. Ядро создает объект в начале запроса из массива `$_SERVER`. Конструктор нужен, например, чтобы собрать запрос для теста.

Читать данные сервера можно методом `get`, через `[]` и в `foreach`. При записи через `[]` объект выбрасывает исключение.

Методы [addFilter](add-filter.md), [rewriteUri](rewrite-uri.md) и [transferUri](transfer-uri.md), а также унаследованные `set` с массивом и `clear` меняют значения. Все они меняют только объект. Массив `$_SERVER` остается прежним.

Часть данных задает клиент, например хост и `User-Agent`. Перед выводом в HTML экранируйте такие значения.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [addFilter](add-filter.md) | Применяет фильтр к данным сервера и сохраняет исходные значения | |
| [getDocumentRoot](get-document-root.md) | Возвращает корневой каталог сайта из `DOCUMENT_ROOT` | |
| [getPersonalRoot](get-personal-root.md) | Возвращает каталог ядра из `BX_PERSONAL_ROOT`, по умолчанию — `/bitrix` | |
| [getHttpHost](get-http-host.md) | Возвращает хост из `HTTP_HOST` | |
| [getServerName](get-server-name.md) | Возвращает имя сервера из `SERVER_NAME` | |
| [getServerAddr](get-server-addr.md) | Возвращает IP-адрес сервера из `SERVER_ADDR` | |
| [getRemoteAddr](get-remote-addr.md) | Возвращает IP-адрес клиента из `REMOTE_ADDR` | |
| [getUserAgent](get-user-agent.md) | Возвращает заголовок `User-Agent` из `HTTP_USER_AGENT` | |
| [getServerPort](get-server-port.md) | Возвращает порт сервера из `SERVER_PORT` | |
| [getRequestScheme](get-request-scheme.md) | Возвращает схему запроса из `REQUEST_SCHEME` | |
| [getRequestUri](get-request-uri.md) | Возвращает адрес запроса из `REQUEST_URI` | |
| [getRequestMethod](get-request-method.md) | Возвращает HTTP-метод из `REQUEST_METHOD` | |
| [getPhpSelf](get-php-self.md) | Возвращает значение `PHP_SELF` | |
| [getScriptName](get-script-name.md) | Возвращает значение `SCRIPT_NAME` | |
| [rewriteUri](rewrite-uri.md) | Заменяет `REQUEST_URI` и `QUERY_STRING` | |
| [transferUri](transfer-uri.md) | Записывает путь к файлу в `REAL_FILE_PATH` и дополняет `QUERY_STRING` | |
| [parseAuthRequest](parse-auth-request.md) | Возвращает данные HTTP-аутентификации Basic или Digest | |

Методы `get*` возвращают `null`, если ключа нет в данных сервера. Исключение — метод [getPersonalRoot](get-personal-root.md), который возвращает `/bitrix`.

## Наследование {#inheritance}

Класс наследует [ParameterDictionary](../type/parameter-dictionary/index.md). Класс `ParameterDictionary` наследует [Dictionary](../type/dictionary/index.md).

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| `__construct(array $arServer)` | Требует массив, `null` не принимает. Убирает из `DOCUMENT_ROOT` прямые и обратные косые черты в конце строки |

### Унаследованные методы {#inherited-methods}

Методы чтения `get`, `getValues`, `toArray`, `isEmpty`, `count` и `jsonSerialize` работают как в классе [Dictionary](../type/dictionary/index.md#methods). Методы [getRaw](../type/parameter-dictionary/get-raw.md) и [toArrayRaw](../type/parameter-dictionary/to-array-raw.md) возвращают значения до первого фильтра [addFilter](add-filter.md). Методы записи работают как в классе [ParameterDictionary](../type/parameter-dictionary/index.md). Метод `setValues` и запись через `[]` выбрасывают `Bitrix\Main\NotSupportedException`.

## Примеры

**Пример.** Код создает объект сервера с подставными данными и выводит хост, адрес и метод запроса:

```php
<?php
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$server = new Server([
    'HTTP_HOST' => 'example.ru',
    'REQUEST_URI' => '/catalog/?unit=kg',
    'REQUEST_METHOD' => 'GET',
]);

echo $server->getHttpHost() . PHP_EOL;
echo $server->getRequestUri() . PHP_EOL;
echo $server->getRequestMethod() . PHP_EOL;
echo $server->get('QUERY_STRING') === null ? 'No QUERY_STRING' : 'QUERY_STRING';
```

Код выведет:

```text
example.ru
/catalog/?unit=kg
GET
No QUERY_STRING
```

Метод `get` вернул `null`, потому что ключа `QUERY_STRING` в данных нет.

## Смотрите также

- [Context::getServer](../context/get-server.md)
- [Request::getServer](../request/get-server.md)
- [HttpRequest](../http-request/index.md)
- [HttpContext](../http-context/index.md)
- [Приложение и контекст](../../../framework/app-and-context.md)
