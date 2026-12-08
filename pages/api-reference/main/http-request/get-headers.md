---
title: Получить заголовки запроса HttpRequest::getHeaders
description: Метод HttpRequest::getHeaders возвращает коллекцию HttpHeaders со всеми заголовками HTTP-запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getHeaders` возвращает все заголовки HTTP-запроса в виде коллекции. Конструктор собирает коллекцию из переменных сервера `HTTP_*`, `CONTENT_TYPE` и `CONTENT_LENGTH`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getHeaders()
```

## Возвращаемое значение

Метод возвращает объект [HttpHeaders](../web/http-headers/index.md). Это та же коллекция, из которой читает метод [getHeader](get-header.md), а не копия.

Коллекция хранит имена заголовков в нижнем регистре через дефис, например `x-unit` и `content-type`. В цикле `foreach` коллекция возвращает имя заголовка и массив его значений.

Основные методы коллекции:

- `get($name, $returnArray = false)` — возвращает первое значение заголовка или массив всех значений, если `returnArray` равен `true`,
- `has($name)` — проверяет, что заголовок есть,
- `getContentType()` — возвращает тип из заголовка `Content-Type` без параметров, в нижнем регистре,
- `toArray()` — возвращает внутренний массив, где ключ — имя заголовка в нижнем регистре, а значение — массив с ключами `name` и `values`.

## Примеры

**Пример.** Код создает запрос и выводит все его заголовки:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server([
        'HTTP_HOST' => 'example.org',
        'HTTP_X_UNIT' => 'kg',
        'CONTENT_TYPE' => 'application/json; charset=UTF-8',
        'REQUEST_METHOD' => 'POST',
    ]),
    [],
    [],
    [],
    []
);

foreach ($request->getHeaders() as $name => $values)
{
    echo $name . ': ' . implode(', ', $values) . "\n";
}

echo $request->getHeaders()->getContentType();
```

Код выведет:

```text
host: example.org
x-unit: kg
content-type: application/json; charset=UTF-8
application/json
```

Переменная `REQUEST_METHOD` — не заголовок, поэтому в коллекцию не попадает.

## Смотрите также

- [HttpRequest::getHeader](get-header.md)
- [HttpHeaders](../web/http-headers/index.md)
