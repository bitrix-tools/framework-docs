---
title: Dictionary — словарь значений
description: Класс Bitrix\Main\Type\Dictionary хранит пары «ключ — значение» в объекте, который работает как массив. От него наследуют объекты запроса, данных сервера, ошибок и cookie.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Type`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 12.0.7

{% endnote %}

## Когда использовать

Класс `Dictionary` хранит пары «ключ — значение» внутри объекта. С объектом работают как с массивом — читают и записывают значения через `[]`, перебирают в `foreach`, считают функцией `count`.

Чаще всего объект словаря приходит из ядра. Методы [HttpRequest::getQueryList](../../http-request/get-query-list.md) и [HttpRequest::getPostList](../../http-request/get-post-list.md) возвращают параметры GET и POST, метод [Context::getServer](../../context/get-server.md) — данные сервера. Методы [get](get.md), [toArray](to-array.md) и [isEmpty](is-empty.md) одинаково работают во всех таких объектах.

Свой объект `Dictionary` создают конструктором, когда метод ждет словарь или когда нужен наследник с проверкой значений, как у [ErrorCollection](../../error-collection/index.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает словарь из массива | |
| [get](get.md) | Возвращает значение по ключу | |
| [set](set.md) | Записывает значение по ключу или заменяет все значения массивом | |
| [getValues](get-values.md) | Возвращает массив значений | |
| [setValues](set-values.md) | Заменяет все значения словаря | |
| [clear](clear.md) | Удаляет все значения | |
| [toArray](to-array.md) | Возвращает значения в виде массива | |
| [isEmpty](is-empty.md) | Проверяет, что в словаре нет значений | 15.5.9 |
| [jsonSerialize](json-serialize.md) | Возвращает массив значений для `json_encode` | |

## Работа с объектом как с массивом

Класс реализует интерфейсы `ArrayAccess`, `Iterator`, `Countable` и `JsonSerializable`.

| Операция | Результат |
| --- | --- |
| `$dictionary['code']` | Возвращает значение по ключу. Если ключа нет, возвращает `null` без предупреждения PHP |
| `$dictionary['code'] = 'kg'` | Записывает значение по ключу |
| `$dictionary[] = 'kg'` | Добавляет значение с числовым ключом, как в массиве |
| `isset($dictionary['code'])` | Проверяет, есть ли ключ. Для ключа со значением `null` возвращает `true`, в отличие от `isset` для массива |
| `unset($dictionary['code'])` | Удаляет значение по ключу |
| `count($dictionary)` | Возвращает число значений |
| `foreach ($dictionary as $key => $value)` | Перебирает пары «ключ — значение» в порядке элементов массива значений |
| `json_encode($dictionary)` | Кодирует массив значений, подробнее — в [jsonSerialize](json-serialize.md) |

Методы `offsetGet`, `offsetSet`, `offsetExists`, `offsetUnset`, `count`, `current`, `key`, `next`, `rewind` и `valid` реализуют эти операции. Код класса отмечает их как внутренние и устаревшие. Не вызывайте их напрямую, используйте синтаксис массива, `count` и `foreach`.

## Особенности

Обход в `foreach` использует внутренний указатель массива значений. Если внутри цикла перебрать тот же объект второй раз, внешний цикл завершится после первого элемента. Для вложенного перебора получите массив методом [toArray](to-array.md).

У класса нет метода `__serialize`. Функция `serialize` сохраняет значения, но после `unserialize` объект `Dictionary` оказывается пустым. Чтобы сохранить словарь, сериализуйте массив из [toArray](to-array.md) и создайте объект заново.

## Наследники

| Класс | Назначение |
| --- | --- |
| [ParameterDictionary](../parameter-dictionary/index.md) | Словарь только для чтения. Запись через `[]`, `unset`, вызовы `set` с ключом и `setValues` выбрасывают `Bitrix\Main\NotSupportedException` |
| [Request](../../request/index.md) | Базовый класс запроса, наследует `ParameterDictionary` |
| [HttpRequest](../../http-request/index.md) | HTTP-запрос, наследует `Request`. Методы словаря читают общий массив GET и POST |
| `Bitrix\Main\Server` | Данные сервера, наследует `ParameterDictionary`. Объект возвращает [Context::getServer](../../context/get-server.md) |
| `Bitrix\Main\Environment` | Переменные окружения, наследует `ParameterDictionary`. Объект возвращает [Context::getEnvironment](../../context/get-environment.md) |
| [ErrorCollection](../../error-collection/index.md) | Коллекция ошибок. Запись через `[]` принимает только объект `Bitrix\Main\Error` |
| [HttpCookies](../../web/http-cookies/index.md) | Набор cookie. Запись через `[]` принимает только объект [Bitrix\Main\Web\Http\Cookie](../../web/http/cookie/index.md) |
| `Bitrix\Main\Copy\ContainerCollection` | Набор контейнеров для копирования. Запись через `[]` принимает только объект `Bitrix\Main\Copy\Container` |
| `Bitrix\Main\Authentication\Policy\RulesCollection` | Набор правил политики безопасности. Метод `getValues` возвращает значения правил, а не объекты правил |

Методы [ParameterDictionary::getRaw](../parameter-dictionary/get-raw.md) и [ParameterDictionary::toArrayRaw](../parameter-dictionary/to-array-raw.md) возвращают значения до фильтра. Если фильтр не применяли, `toArrayRaw` возвращает `null`, а `getRaw` — текущее значение.

## Смотрите также

- [Request](../../request/index.md)
- [HttpRequest](../../http-request/index.md)
- [Collection](../collection/index.md)
