---
title: Расшифровать cookie CookiesCrypter::decrypt
description: Метод CookiesCrypter::decrypt собирает части cookie и расшифровывает значение. Незашифрованное значение возвращает как есть, при ошибке — пустую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CookiesCrypter::decrypt` расшифровывает значение cookie, которое ядро получило в запросе. Метод вызывается из `HttpRequest` при подготовке cookie запроса.

Сигнатура метода в классе `Bitrix\Main\Web\CookiesCrypter`:

```php
public function decrypt(string $name, string $value, iterable $cookies): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя cookie без префикса из настроек ядра |
| value\* | `string` | Значение главной cookie из запроса |
| cookies\* | `iterable` | Части cookie в виде «имя без префикса — значение». `HttpRequest` передает cookie сайта, которые не нужно расшифровывать: среди них есть и части |

## Возвращаемое значение

Метод возвращает расшифрованное значение. Если значение не нужно расшифровывать, возвращает его как есть. Если подпись или расшифровка не прошли, возвращает пустую строку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\SystemException` | В секции `crypto` конфигурации ядра нет ключа `crypto_key` |

## Особенности

- Метод проверяет значение методом [shouldDecrypt](should-decrypt.md). Для обычной cookie он возвращает значение без изменений.
- Части метод выбирает по именам из главной cookie. Часть, которой нет в наборе, остается незаполненной, и расшифровка тогда не проходит.
- Исключение `SecurityException` метод перехватывает и возвращает пустую строку. Так ядро пропускает cookie, которую нельзя расшифровать, и не прерывает запрос.
- Имена частей в параметре `cookies` должны быть без префикса из настроек ядра. `HttpRequest` отрезает префикс до вызова метода.

## Примеры

**Пример.** Код шифрует cookie и расшифровывает ее обратно:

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

$cookies = [
    $cookie->getOriginalName() . '_0' => $parts[1]->getValue(),
];

echo $crypter->decrypt($cookie->getOriginalName(), $parts[0]->getValue(), $cookies);
```

Код выведет `Заказ №42`.

## Смотрите также

- [CookiesCrypter::encrypt](encrypt.md)
- [CookiesCrypter::shouldDecrypt](should-decrypt.md)
