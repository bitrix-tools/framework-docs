---
title: Перенести атрибуты в другую cookie CryptoCookie::copyAttributesTo
description: Метод CryptoCookie::copyAttributesTo копирует в переданную cookie домен, срок, HttpOnly, режим передачи, путь и Secure. Имя, значение и SameSite не копирует.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CryptoCookie::copyAttributesTo` переносит атрибуты шифрованной cookie в другую cookie. Так ядро задает одинаковые атрибуты всем частям, на которые делится шифрованное значение.

Сигнатура метода в классе `Bitrix\Main\Web\CryptoCookie`:

```php
public function copyAttributesTo(Cookie $cookie): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cookie\* | `Cookie` | Cookie, в которую метод переносит атрибуты. Передавайте объект `Bitrix\Main\Web\Cookie` или его наследника |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод копирует домен, срок действия, признак `HttpOnly`, режим передачи, путь и признак `Secure`.
- Метод не копирует имя, значение и режим `SameSite`. Имя и значение части задает [CookiesCrypter](../cookies-crypter/index.md). Режим, заданный через `setSameSite`, в части не попадает: части получают `SameSite` из ключа `samesite` секции `cookies` в `.settings.php`. Если ключа нет, атрибут не отправляется.
- Метод вызывает у переданной cookie метод `setSpread`, а он объявлен только в классе `Bitrix\Main\Web\Cookie`. Параметр объявлен как `Cookie` — класс `Bitrix\Main\Web\Cookie`, поэтому объект `Bitrix\Main\Web\Http\Cookie` не подходит по типу. Передавайте объект `Cookie` или его наследника.
- Метод вызывается из `CookiesCrypter` для каждой части шифрованной cookie.

## Примеры

**Пример.** Код переносит атрибуты шифрованной cookie в обычную:

```php
<?php
use Bitrix\Main\Web\Cookie;
use Bitrix\Main\Web\CryptoCookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$source = new CryptoCookie('demo_token', 'Заказ №42');
$source->setDomain('example.ru');
$source->setExpires(1893456000);
$source->setSameSite(Cookie::SAME_SITE_LAX);

$target = new Cookie('demo_token_part', '');
$source->copyAttributesTo($target);

echo $target->getDomain() . PHP_EOL;
echo $target->getExpires() . PHP_EOL;
echo $target->getName() . PHP_EOL;
var_dump($target->getSameSite());
```

Код выведет:

```text
example.ru
1893456000
BITRIX_SM_demo_token_part
NULL
```

Имя и `SameSite` метод не перенес, поэтому у получателя остается имя из конструктора и незаданный режим.

Проверка: если передать `Bitrix\Main\Web\Http\Cookie`, вызов завершится ошибкой типа.

```php
<?php
use Bitrix\Main\Web\CryptoCookie;
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$source = new CryptoCookie('demo_token', 'Заказ №42');

try
{
    $source->copyAttributesTo(new Cookie('demo_token_part', ''));
}
catch (\TypeError $e)
{
    echo get_class($e) . PHP_EOL;
    echo strstr($e->getMessage(), ', called in', true);
}
```

Код выведет:

```text
TypeError
Bitrix\Main\Web\CryptoCookie::copyAttributesTo(): Argument #1 ($cookie) must be of type Bitrix\Main\Web\Cookie, Bitrix\Main\Web\Http\Cookie given
```

## Смотрите также

- [Cookie — cookie ответа сайта](../cookie/index.md)
- [CookiesCrypter](../cookies-crypter/index.md)
- [Защищенные cookie](../../../../security/secure-cookies.md)
