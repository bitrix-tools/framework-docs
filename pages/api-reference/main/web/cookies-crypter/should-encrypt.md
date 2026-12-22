---
title: Проверить, нужно ли шифровать cookie CookiesCrypter::shouldEncrypt
description: Метод CookiesCrypter::shouldEncrypt возвращает true, если cookie имеет тип CryptoCookie.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CookiesCrypter::shouldEncrypt` проверяет, нужно ли шифровать cookie перед отправкой.

Сигнатура метода в классе `Bitrix\Main\Web\CookiesCrypter`:

```php
public function shouldEncrypt(Cookie $cookie): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cookie\* | `Cookie` | Проверяемая cookie |

## Возвращаемое значение

Метод возвращает `true`, если передан объект [CryptoCookie](../crypto-cookie/index.md), и `false` для остальных cookie.

## Особенности

- Метод проверяет только тип объекта. Он не смотрит на имя, значение и настройки cookie.
- Метод вызывается из `HttpResponse` при отправке cookie: обычную cookie ядро отправляет как есть, шифрованную передает в [encrypt](encrypt.md).

## Примеры

**Пример.** Код проверяет обычную и шифрованную cookie:

```php
<?php
use Bitrix\Main\Web\Cookie;
use Bitrix\Main\Web\CookiesCrypter;
use Bitrix\Main\Web\CryptoCookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$crypter = new CookiesCrypter();

var_dump($crypter->shouldEncrypt(new Cookie('demo_city', 'Москва')));
var_dump($crypter->shouldEncrypt(new CryptoCookie('demo_token', 'Заказ №42')));
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [CookiesCrypter::encrypt](encrypt.md)
- [CryptoCookie](../crypto-cookie/index.md)
