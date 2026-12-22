---
title: Разобрать ключ JSON Web Key JWK::parseKey
description: Статический метод JWK::parseKey превращает ключ RSA с полями n и e в ключ OpenSSL. Закрытый ключ и другие типы не поддерживает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `JWK::parseKey` превращает один ключ JSON Web Key в ключ OpenSSL. Такой ключ принимает [JWT::decode](../jwt/decode.md) при проверке подписи.

Сигнатура метода в классе `Bitrix\Main\Web\JWK`:

```php
public static function parseKey($source)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| source\* | `array` \| `object` | Ключ JSON Web Key с полями `kty`, `n` и `e` |

## Возвращаемое значение

Метод возвращает открытый ключ OpenSSL: в PHP 8 это объект `OpenSSLAsymmetricKey`. Комментарий метода обещает `resource`, но расширение OpenSSL в PHP 8 возвращает объект.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\UnexpectedValueException` | В ключе есть поле `d`: закрытый ключ RSA метод не поддерживает. Текст — `Failed to parse JWK: RSA private key is not supported` |
| `\UnexpectedValueException` | Ключ пустой, в нем нет `kty`, `n` или `e`, тип `kty` не `RSA`, либо OpenSSL не принял ключ. Текст — `Failed to parse JWK` |

## Особенности

- Метод поддерживает только тип `kty` со значением `RSA` и читает из ключа два поля: модуль `n` и экспоненту `e`. Оба поля в Base64 URL-safe, метод декодирует их сам.
- Метод собирает из `n` и `e` ключ в формате PEM и передает его функции `openssl_pkey_get_public`.

## Примеры

**Пример.** Код создает ключ RSA, собирает из него ключ JSON Web Key и разбирает его:

```php
<?php
use Bitrix\Main\Web\JWK;
use Bitrix\Main\Web\JWT;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$resource = openssl_pkey_new(['private_key_bits' => 2048, 'private_key_type' => OPENSSL_KEYTYPE_RSA]);
$details = openssl_pkey_get_details($resource);

$jwk = [
    'kty' => 'RSA',
    'n' => JWT::urlsafeB64Encode($details['rsa']['n']),
    'e' => JWT::urlsafeB64Encode($details['rsa']['e']),
    'kid' => 'demo-key-1',
];

$key = JWK::parseKey($jwk);

echo get_class($key);
```

Код выведет `OpenSSLAsymmetricKey`.

## Смотрите также

- [JWK::parseKeySet](parse-key-set.md)
- [JWT::decode](../jwt/decode.md)
