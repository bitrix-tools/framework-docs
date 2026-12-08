---
title: Получить cookie по полному имени HttpRequest::getCookieRaw
description: Метод HttpRequest::getCookieRaw возвращает значение cookie по полному имени, без отбора по префиксу и без расшифровки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getCookieRaw` возвращает значение cookie по полному имени, как его передал браузер. Метод не отбирает cookie по префиксу сайта и не расшифровывает значения.

Аналог в классическом API — элемент массива `$_COOKIE`.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getCookieRaw($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает полное имя cookie, например `BITRIX_SM_UNIT` или `theme`. Регистр букв учитывается |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает значение cookie как есть. Значение зашифрованной cookie метод возвращает в зашифрованном виде. Если cookie нет, метод возвращает `null`.

## Особенности

Метод нужен для cookie без префикса сайта, например cookie сторонних скриптов. Cookie сайта читайте методом [getCookie](get-cookie.md). Он принимает имя без префикса и расшифровывает значение.

## Примеры

**Пример.** Код создает запрос с cookie и читает их по полному имени:

```php
<?php
use Bitrix\Main\HttpRequest;
use Bitrix\Main\Server;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = new HttpRequest(
    new Server([]),
    [],
    [],
    [],
    ['BITRIX_SM_UNIT' => 'kg', 'theme' => 'dark']
);

var_dump($request->getCookieRaw('theme'), $request->getCookieRaw('BITRIX_SM_UNIT'), $request->getCookieRaw('UNIT'));
```

Код выведет `string(4) "dark" string(2) "kg" NULL`.

## Смотрите также

- [HttpRequest::getCookieRawList](get-cookie-raw-list.md)
- [HttpRequest::getCookie](get-cookie.md)
