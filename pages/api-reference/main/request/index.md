---
title: Request — базовый класс запроса
description: Абстрактный класс Bitrix\Main\Request хранит параметры и данные сервера запроса, определяет запрошенную страницу, проверяет административный раздел и AJAX-запрос.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 12.0.7

{% endnote %}

## Когда использовать

Класс `Request` — общий предок объектов запроса. Объект текущего запроса возвращает метод [Context::getRequest](../context/get-request.md). Для HTTP-запроса и при запуске из консоли это объект [HttpRequest](../http-request/index.md). Он добавляет к методам `Request` чтение GET- и POST-параметров, cookie, заголовков и загруженных файлов.

Методы `Request` определяют запрошенную страницу и ее каталог, проверяют административный раздел и AJAX-запрос, применяют фильтры к параметрам запроса.

Параметры запроса доступны только для чтения. Методы `set`, `setValues` и запись через синтаксис массива выбрасывают исключение. Исключения из правила — метод `clear` и вызов `set` с массивом.

Класс абстрактный, создать объект `Request` конструктором нельзя.

Подробнее — в статье [Request и Response](../../../framework/request-response.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [addFilter](add-filter.md) | Применяет фильтр к параметрам запроса и сохраняет исходные значения | |
| [getServer](get-server.md) | Возвращает объект `Server` с данными сервера запроса | |
| [getPhpSelf](get-php-self.md) | Возвращает значение `PHP_SELF` из данных сервера | |
| [getScriptName](get-script-name.md) | Возвращает значение `SCRIPT_NAME` из данных сервера | |
| [getRequestedPage](get-requested-page.md) | Возвращает путь к запрошенной странице | |
| [getRequestedPageDirectory](get-requested-page-directory.md) | Возвращает каталог запрошенной страницы с косой чертой в конце | |
| [isAdminSection](is-admin-section.md) | Проверяет, относится ли запрос к административному разделу | |
| [isAjaxRequest](is-ajax-request.md) | Проверяет, пришел ли запрос через AJAX | 15.5.0 |

## Наследование

Класс наследует `Bitrix\Main\Type\ParameterDictionary`, а `ParameterDictionary` наследует [Bitrix\Main\Type\Dictionary](../type/dictionary/index.md). Через `Dictionary` класс реализует интерфейсы `ArrayAccess`, `Iterator`, `Countable` и `JsonSerializable`.

Наследник вызывает конструктор `__construct(Server $server, array $request)`. Конструктор сохраняет объект сервера и массив параметров запроса.

### Унаследованные методы

| Метод | Описание |
| --- | --- |
| `get($name)` | Возвращает значение параметра. Если параметра нет, возвращает `null` |
| `getRaw($name)` | Возвращает значение параметра до первого фильтра [addFilter](add-filter.md). Если параметра нет, возвращает `null` |
| `getValues()`, `toArray()` | Возвращают массив параметров |
| `toArrayRaw()` | Возвращает массив параметров до первого фильтра [addFilter](add-filter.md). Если фильтров не было, возвращает `null` |
| `isEmpty()` | Проверяет, что параметров нет |
| `set($name, $value = null)`, `setValues($values)` | Выбрасывают `Bitrix\Main\NotSupportedException`. Если передать в `set` массив, метод заменит все параметры без исключения |
| `clear()` | Удаляет все параметры |
| `count($request)`, `jsonSerialize()` | Возвращают количество параметров и массив параметров |

Запись и удаление параметра через синтаксис массива, например `$request['unit'] = 'kg'`, выбрасывают `Bitrix\Main\NotSupportedException`.

## Наследники

| Класс | Назначение |
| --- | --- |
| [HttpRequest](../http-request/index.md) | Описывает HTTP-запрос с параметрами GET и POST, cookie, заголовками, файлами, JSON, адресом и методом запроса |

Класс `HttpRequest` переопределяет методы [addFilter](add-filter.md) и [getRequestedPage](get-requested-page.md). Других наследников в модуле `main` нет.

## Смотрите также

- [Context::getRequest](../context/get-request.md)
- [Context::getServer](../context/get-server.md)
- [Request и Response](../../../framework/request-response.md)
