---
title: Отфильтровать значения IRequestFilter::filter
description: Метод IRequestFilter::filter получает параметры запроса или сервера массивом и возвращает измененные значения. Результат null оставляет значения без изменений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `IRequestFilter::filter` получает массив значений и возвращает новые значения. Метод вызывают [Request::addFilter](../../request/add-filter.md), `HttpRequest::addFilter` и `Server::addFilter`.

Сигнатура метода в интерфейсе `Bitrix\Main\Type\IRequestFilter`:

```php
function filter(array $values);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| values\* | `array` | Передает текущие значения запроса или сервера. Вид массива зависит от того, кто вызвал метод, см. «Особенности» |

## Возвращаемое значение

Метод возвращает массив новых значений. Результат `null` или пустой массив оставляет значения без изменений.

## Особенности

[HttpRequest](../../http-request/index.md) вызывает метод дважды.

1. С общим массивом параметров GET и POST вида `имя => значение`. Результат целиком заменяет общий массив, из которого читают метод `get` и доступ через `[]`.
2. С массивом из ключей `get`, `post`, `files`, `cookie` и `json`. В каждом ключе — массив параметров своего раздела, в `cookie` — cookie без расшифровки. Запрос заменяет только те разделы, ключи которых есть в результате и не равны `null`.

Если второй вызов вернул раздел `get` или `post`, запрос заново собирает общий массив параметров из GET и POST. Изменения первого вызова при этом теряются. Поэтому параметры GET и POST достаточно изменить во втором вызове.

`Server::addFilter` вызывает метод один раз с массивом данных сервера.

Результат заменяет массив или раздел целиком, поэтому фильтр возвращает весь массив или раздел, а не только измененные значения.

## Примеры

**Пример.** Фильтр ничего не меняет, а только запоминает ключи массива при каждом вызове. Код показывает, с какими массивами `HttpRequest` вызывает фильтр:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;
use Bitrix\Main\Type\IRequestFilter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$traceFilter = new class implements IRequestFilter
{
    public array $calls = [];

    public function filter(array $values)
    {
        $this->calls[] = implode(',', array_keys($values));

        return null;
    }
};

$request = new HttpRequest(new Server($_SERVER), ['unit' => 'kg'], [], [], []);
$request->addFilter($traceFilter);

echo implode(PHP_EOL, $traceFilter->calls);
```

Код выведет:

```text
unit
get,post,files,cookie,json
```

Первый вызов получил общий массив параметров, второй — массив разделов.

## Смотрите также

- [IRequestFilter](index.md)
- [Request::addFilter](../../request/add-filter.md)
- [ParameterDictionary::getRaw](../parameter-dictionary/get-raw.md)
