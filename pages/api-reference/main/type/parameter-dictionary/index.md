---
title: ParameterDictionary — словарь параметров только для чтения
description: Класс Bitrix\Main\Type\ParameterDictionary хранит параметры запроса, сервера или окружения, запрещает запись и возвращает значения до первого фильтра.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Type`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Объект `ParameterDictionary` возвращают методы ядра, конструктором его обычно не создают. Его возвращают методы запроса [getQueryList](../../http-request/get-query-list.md), [getPostList](../../http-request/get-post-list.md), [getFileList](../../http-request/get-file-list.md), [getCookieList](../../http-request/get-cookie-list.md), [getCookieRawList](../../http-request/get-cookie-raw-list.md) и [getJsonList](../../http-request/get-json-list.md). Классы запроса, сервера и окружения наследуют `ParameterDictionary`.

Значения читают так же, как у [Dictionary](../dictionary/index.md), — методом `get`, через `[]` и в `foreach`. Запись и удаление значения через `[]` выбрасывают исключение.

Метод [Request::addFilter](../../request/add-filter.md) заменяет значения запроса отфильтрованными, метод `Server::addFilter` — значения сервера. Методы [getRaw](get-raw.md) и [toArrayRaw](to-array-raw.md) возвращают значения до первого фильтра.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getRaw](get-raw.md) | Возвращает значение параметра до первого фильтра | |
| [toArrayRaw](to-array-raw.md) | Возвращает массив параметров до первого фильтра | |

## Наследование

Класс наследует [Dictionary](../dictionary/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| `offsetSet` — запись через `[]` | Запись, например `$queryList['unit'] = 'kg'`, и вызов [set](../dictionary/set.md) с ключом выбрасывают `Bitrix\Main\NotSupportedException` с текстом `Can not set readonly values.` |
| `offsetUnset` — удаление через `unset` | Удаление, например `unset($queryList['unit'])`, выбрасывает `Bitrix\Main\NotSupportedException` с текстом `Can not unset readonly values.` |
| [setValues](../dictionary/set-values.md) | Выбрасывает `Bitrix\Main\NotSupportedException` с текстом `Can not set readonly values.` |

### Унаследованные методы

Остальные методы работают как в классе [Dictionary](../dictionary/index.md#methods). Метод [set](../dictionary/set.md) с массивом заменяет все значения, метод [clear](../dictionary/clear.md) удаляет их. Исключения эти методы не выбрасывают, а значения до фильтра не меняют.

## Наследники

| Класс | Назначение |
| --- | --- |
| [Request](../../request/index.md) | Абстрактный базовый класс запроса |
| [HttpRequest](../../http-request/index.md) | HTTP-запрос, наследует `Request` |
| [Bitrix\Main\Server](../../server/index.md) | Данные сервера. Метод [Context::getServer](../../context/get-server.md) возвращает этот объект |
| `Bitrix\Main\Environment` | Переменные окружения. Метод [Context::getEnvironment](../../context/get-environment.md) возвращает этот объект. Фильтра у класса нет, поэтому `toArrayRaw` всегда возвращает `null` |

## Примеры

**Пример.** Код читает параметр строки запроса и пробует его изменить:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\NotSupportedException;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(new Server($_SERVER), ['unit' => 'kg'], [], [], []);
$queryList = $request->getQueryList();

echo $queryList->get('unit') . PHP_EOL;

try
{
    $queryList['unit'] = 'g';
}
catch (NotSupportedException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет значение параметра и текст исключения:

```text
kg
Can not set readonly values.
```

## Смотрите также

- [Dictionary](../dictionary/index.md)
- [Request::addFilter](../../request/add-filter.md)
- [HttpRequest](../../http-request/index.md)
