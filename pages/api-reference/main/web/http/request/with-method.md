---
title: Сменить метод HTTP Request::withMethod
description: Метод Request::withMethod возвращает копию запроса с другим методом HTTP.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::withMethod` возвращает копию запроса с другим методом HTTP.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Request`:

```php
public function withMethod(string $method): RequestInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| method\* | `string` | Задает метод HTTP, например `PUT`. Константы есть в классе `Bitrix\Main\Web\Http\Method` |

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\Web\Http\Request`.

## Особенности

- Метод не меняет исходный объект. Он возвращает копию запроса с копиями URI и заголовков. Тело копии работает с тем же потоком, что и исходный запрос. Запись в тело копии меняет тело исходного запроса.
- Метод не проверяет и не меняет значение. Сохранится любая строка, например `post` в нижнем регистре или несуществующий метод.

## Примеры

**Пример.** Код получает из запроса GET запрос DELETE к тому же адресу:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new Request('GET', new Uri('https://example.com/api/orders/15/'));
$deleteRequest = $request->withMethod('DELETE');

echo $request->getMethod() . ' ' . $deleteRequest->getMethod();
```

Код выведет `GET DELETE`.

## Смотрите также

- [Request::getMethod](get-method.md)
