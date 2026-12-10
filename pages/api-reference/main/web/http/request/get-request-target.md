---
title: Получить цель запроса Request::getRequestTarget
description: Метод Request::getRequestTarget возвращает цель запроса для стартовой строки HTTP. Метод собирает цель из пути и строки запроса URI или возвращает значение из withRequestTarget.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::getRequestTarget` возвращает цель запроса — то, что стоит в стартовой строке HTTP после метода, например `GET /catalog/?page=2 HTTP/1.1`.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Request`:

```php
public function getRequestTarget(): string
```

## Возвращаемое значение

Метод возвращает строку. Если цель задана методом [withRequestTarget](with-request-target.md), метод возвращает ее. Иначе метод собирает цель из пути и строки запроса URI и разделяет их знаком `?`. Для пустого пути метод подставляет `/`.

## Особенности

- Фрагмент URI после `#` в цель не входит.
- Цель собирается из URI при каждом вызове. Если изменить объект, который вернул [getUri](get-uri.md), изменится и цель.

## Примеры

**Пример.** Код получает цель запроса из URI:

```php
<?php
use Bitrix\Main\Web\Http\Request;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new Request('GET', new Uri('https://example.com/catalog/?page=2#top'));

echo $request->getRequestTarget();
```

Код выведет `/catalog/?page=2`.

## Смотрите также

- [Request::withRequestTarget](with-request-target.md)
- [Request::getUri](get-uri.md)
