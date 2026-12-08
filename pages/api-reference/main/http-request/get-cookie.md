---
title: Получить значение cookie сайта HttpRequest::getCookie
description: Метод HttpRequest::getCookie возвращает значение cookie сайта по имени без префикса BITRIX_SM_ и расшифровывает зашифрованные cookie.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HttpRequest::getCookie` возвращает значение cookie сайта. Имя передают без префикса, например для cookie `BITRIX_SM_UNIT` — `UNIT`. Зашифрованные cookie метод возвращает уже расшифрованными.

Аналог в классическом API — метод `$APPLICATION->get_cookie`. Он не расшифровывает cookie и для отсутствующей cookie возвращает пустую строку.

Сигнатура метода в классе `Bitrix\Main\HttpRequest`:

```php
public function getCookie($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя cookie без префикса, например `UNIT`. Регистр букв учитывается |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает значение cookie, обычно строку. Если cookie нет, метод возвращает `null`.

Если зашифрованную cookie не удалось расшифровать, метод возвращает пустую строку. Если в `.settings.php` нет параметра `crypto_key` в секции `crypto`, а в запросе есть зашифрованная cookie, конструктор запроса выбрасывает исключение `Bitrix\Main\SystemException`.

## Особенности

Метод видит только cookie, имя которых начинается с префикса сайта. Префикс — значение параметра `cookie_name` модуля `main` и знак `_`. По умолчанию параметр равен `BITRIX_SM`, и префикс — `BITRIX_SM_`. Метод сравнивает префикс с учетом регистра букв.

Cookie без префикса, например cookie сторонних скриптов, метод не возвращает. Их читает метод [getCookieRaw](get-cookie-raw.md) по полному имени.

Класс `Bitrix\Main\Web\Cookie` создает cookie с префиксом и сам добавляет префикс к имени. Cookie добавляют в ответ методом [HttpResponse::addCookie](../http-response/add-cookie.md).

## Примеры

**Пример.** Код читает cookie `UNIT` текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$unit = Context::getCurrent()->getRequest()->getCookie('UNIT');

echo $unit !== null ? htmlspecialcharsbx($unit) : 'No cookie';
```

Если браузер передал cookie `BITRIX_SM_UNIT=kg`, код выведет `kg`. При запуске из консоли код выведет `No cookie`.

**Пример.** Код создает запрос с двумя cookie и показывает, какие из них видит метод:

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

var_dump($request->getCookie('UNIT'), $request->getCookie('theme'), $request->getCookieRaw('theme'));
```

Если параметр `cookie_name` не меняли, код выведет `string(2) "kg" NULL string(4) "dark"`.

## Смотрите также

- [HttpRequest::getCookieList](get-cookie-list.md)
- [HttpRequest::getCookieRaw](get-cookie-raw.md)
- [HttpResponse::addCookie](../http-response/add-cookie.md)
- [Cookie](../../../framework/cookies.md)
