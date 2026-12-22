---
title: Зашифровать cookie CookiesCrypter::encrypt
description: Метод CookiesCrypter::encrypt шифрует значение CryptoCookie и делит его на части, которые вместе с именем помещаются в 4096 байт. Возвращает главную cookie и части.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CookiesCrypter::encrypt` шифрует значение cookie и делит результат на части, которые помещаются в одну cookie. Метод вызывается из `HttpResponse`, когда ядро отправляет cookie с типом [CryptoCookie](../crypto-cookie/index.md).

Сигнатура метода в классе `Bitrix\Main\Web\CookiesCrypter`:

```php
public function encrypt(CryptoCookie $cookie): iterable
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| cookie\* | `CryptoCookie` | Cookie, значение которой нужно зашифровать |

## Возвращаемое значение

Метод возвращает массив объектов `Bitrix\Main\Web\Cookie`. Первый элемент — главная cookie с исходным именем, дальше идут части.

Главная cookie хранит префикс `-crpt-` и список имен частей через запятую, например `-crpt-demo_secret_0`. Части получают имена `<имя>_0`, `<имя>_1` и так далее, длина части не больше `4096 - 3 - длина имени`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\SystemException` | В секции `crypto` конфигурации ядра нет ключа `crypto_key` |
| `\Bitrix\Main\Security\SecurityException` | Не удалось зашифровать значение, например из-за ошибки расширения OpenSSL |

## Особенности

- Значение сжимается функцией `gzencode`, если она есть, получает метку версии `v2`, подпись и шифруется ключом `crypto_key` с суффиксом `cookiecrypter`.
- Результат кодируется в URL-safe Base64. Так зашифрованное значение можно передать в cookie без экранирования.
- Атрибуты cookie метод переносит в каждую часть через [CryptoCookie::copyAttributesTo](../crypto-cookie/copy-attributes-to.md). Режим, заданный через `setSameSite`, в части не попадает: они получают `SameSite` из ключа `samesite` секции `cookies` в `.settings.php`. Если ключа нет, атрибут не отправляется.
- Главная cookie идет первой в результате. Код `HttpResponse` отправляет части в этом порядке.
- Метод не отправляет cookie и не меняет исходный объект.

## Примеры

**Пример.** Код шифрует cookie и выводит число частей, их имена и префикс главной cookie:

```php
<?php
use Bitrix\Main\Web\CookiesCrypter;
use Bitrix\Main\Web\CryptoCookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$crypter = new CookiesCrypter();
$cookie = new CryptoCookie('demo_secret', 'Заказ №42');

$parts = [];
foreach ($crypter->encrypt($cookie) as $part)
{
    $parts[] = $part;
}

echo count($parts) . PHP_EOL;
echo $parts[0]->getName() . PHP_EOL;
echo $parts[1]->getName() . PHP_EOL;
echo substr($parts[0]->getValue(), 0, 6);
```

Код выведет:

```text
2
BITRIX_SM_demo_secret
BITRIX_SM_demo_secret_0
-crpt-
```

## Смотрите также

- [CookiesCrypter::decrypt](decrypt.md)
- [Защищенные cookie](../../../../security/secure-cookies.md)
