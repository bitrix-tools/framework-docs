---
title: Подписать строку JWT::sign
description: Метод JWT::sign подписывает строку алгоритмом HS*, RS* или ES256 и возвращает подпись в двоичном виде.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `JWT::sign` подписывает строку выбранным алгоритмом. Метод [encode](encode.md) вызывает его для подписи токена. Алгоритмы HS\* используют `hash_hmac`, алгоритмы RS\* и ES256 — `openssl_sign`.

Сигнатура метода в классе `Bitrix\Main\Web\JWT`:

```php
public static function sign($msg, $key, $alg = 'HS256')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| msg\* | `string` | Задает строку для подписи |
| key\* | `string` | Задает ключ. Для HS\* — секретный ключ, для RS\* и ES256 — приватный ключ строкой PEM или ключ OpenSSL |
| alg | `string` | Задает алгоритм подписи. По умолчанию — `HS256` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP их не объявляет.

## Возвращаемое значение

Метод возвращает подпись в двоичном виде. Для `HS256` это 32 байта. Для `ES256` метод переводит подпись OpenSSL из формата DER в значения `r` и `s` подряд. С ключом на кривой P-256 это 64 байта, по 32 байта на значение.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\DomainException` | Алгоритм не поддерживается или `openssl_sign` не смог подписать данные |

## Особенности

Метода для отдельной проверки подписи в классе нет. Подпись проверяет [decode](decode.md) при проверке токена.

## Примеры

**Пример.** Код подписывает строку и выводит подпись в base64url:

```php
<?php
use Bitrix\Main\Web\JWT;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signature = JWT::sign('hello', 'secret-key', 'HS256');

echo strlen($signature) . PHP_EOL;
echo JWT::urlsafeB64Encode($signature);
```

Код выведет `32` и `mOf_uWS7Wj-QLbH8EBpbqpi28s1WhYIQydcPJqx2L8c`.

## Смотрите также

- [JWT::encode](encode.md)
- [JWT::urlsafeB64Encode](urlsafe-b64-encode.md)
