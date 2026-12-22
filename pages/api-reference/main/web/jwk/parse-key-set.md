---
title: Разобрать набор ключей JWK::parseKeySet
description: Статический метод JWK::parseKeySet разбирает набор ключей JSON Web Key и возвращает ключи OpenSSL с индексами kid. Неверные ключи пропускает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `JWK::parseKeySet` разбирает набор ключей JSON Web Key и возвращает ключи OpenSSL. Такой набор принимает [JWT::decode](../jwt/decode.md) и выбирает из него ключ по `kid`.

Сигнатура метода в классе `Bitrix\Main\Web\JWK`:

```php
public static function parseKeySet($source)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| source\* | `string` \| `array` \| `object` | Набор ключей: строка JSON, массив или объект. Подходит набор с полем `keys`, список ключей или один ключ в виде объекта PHP. Один ключ в виде массива разбирает [parseKey](parse-key.md). Строку JSON с одним ключом сначала преобразуйте в массив функцией `json_decode` |

## Возвращаемое значение

Метод возвращает массив, где ключ — идентификатор `kid` ключа, а значение — ключ OpenSSL. Если у ключа нет `kid`, его индексом становится порядковый номер. Если ключи набора лежат в массиве со строковыми индексами, метод сохраняет эти индексы, а `kid` не учитывает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\UnexpectedValueException` | Ни один ключ набора не разобрался. Текст — `Failed to parse JWK` |

## Особенности

- Ключи, которые не разобрались, метод молча пропускает. Ошибку он выбрасывает, только когда не разобрался ни один ключ.
- Строку метод сначала разбирает функцией `json_decode` с флагом `true`. Если после разбора получается не массив, ключей не будет и метод выбросит исключение.
- Объект с полем `keys` метод приводит к массиву и берет список из этого поля. Любой другой объект он считает одним ключом.

## Примеры

**Пример.** Код разбирает набор из верного и неверного ключа:

```php
<?php
use Bitrix\Main\Web\JWK;
use Bitrix\Main\Web\JWT;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$resource = openssl_pkey_new(['private_key_bits' => 2048, 'private_key_type' => OPENSSL_KEYTYPE_RSA]);
$details = openssl_pkey_get_details($resource);

$set = JWK::parseKeySet([
    'keys' => [
        [
            'kty' => 'RSA',
            'n' => JWT::urlsafeB64Encode($details['rsa']['n']),
            'e' => JWT::urlsafeB64Encode($details['rsa']['e']),
            'kid' => 'demo-key-1',
        ],
        ['kty' => 'oct', 'k' => 'demo-secret'],
    ],
]);

print_r(array_keys($set));
echo get_class(reset($set));
```

Код выведет:

```text
Array
(
    [0] => demo-key-1
)
OpenSSLAsymmetricKey
```

Ключ с типом `oct` метод пропустил, в наборе остался один ключ.

**Пример.** Код проверяет токен набором разобранных ключей:

```php
<?php
use Bitrix\Main\Web\JWK;
use Bitrix\Main\Web\JWT;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$resource = openssl_pkey_new(['private_key_bits' => 2048, 'private_key_type' => OPENSSL_KEYTYPE_RSA]);
openssl_pkey_export($resource, $privateKey);
$details = openssl_pkey_get_details($resource);

$jwk = [
    'kty' => 'RSA',
    'n' => JWT::urlsafeB64Encode($details['rsa']['n']),
    'e' => JWT::urlsafeB64Encode($details['rsa']['e']),
    'kid' => 'demo-key-1',
];

$token = JWT::encode(['sub' => 'demo-user'], $privateKey, 'RS256', 'demo-key-1');
$payload = JWT::decode($token, JWK::parseKeySet(['keys' => [$jwk]]), ['RS256']);

echo $payload->sub;
```

Код выведет `demo-user`.

## Смотрите также

- [JWK::parseKey](parse-key.md)
- [JWT::decode](../jwt/decode.md)
