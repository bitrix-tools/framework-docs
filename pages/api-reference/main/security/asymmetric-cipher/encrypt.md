---
title: Зашифровать данные AsymmetricCipher::encrypt
description: Метод AsymmetricCipher::encrypt шифрует данные кусками под размер ключа RSA и возвращает результат в кодировке base64.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AsymmetricCipher::encrypt` шифрует данные асимметричным ключом и возвращает результат в кодировке `base64`. Вызывайте его у готовой реализации, например у `PublicKeyCipher` или `PrivateKeyCipher`.

Сигнатура метода в классе `Bitrix\Main\Security\AsymmetricCipher`:

```php
public function encrypt($data, $key): bool|string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `string` | Задает строку для шифрования |
| key\* | `string` | Задает ключ RSA: открытый для `PublicKeyCipher`, закрытый для `PrivateKeyCipher` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает строку `string` в кодировке `base64` или `false`, если хотя бы один кусок зашифровать не удалось. Значение `true` метод не возвращает, несмотря на тип `bool|string`.

Длина результата зависит от размера ключа: каждый кусок превращается в блок длиной `bits / 8` байт, а `base64` увеличивает результат примерно на треть. Например, два куска с ключом 2048 бит дают 512 байт до кодирования.

## Особенности

Метод режет данные на куски по `bits / 8 - 11` байт. Вычитаются 11 байт, которые схема выравнивания PKCS#1 оставляет служебными. Для ключа 2048 бит кусок составляет 245 байт, поэтому строка длиннее 245 байт шифруется в два блока.

Кодируется в `base64` весь результат целиком, а не каждый кусок отдельно. Расшифровывать нужно тоже всю строку.

Пустая строка дает пустой результат: `base64_encode('')` возвращает `''`.

Ключ метод не проверяет: если `getKeyInfo` не разобрал ключ, поведение зависит от реализации.

## Примеры

**Пример.** Код создает пару ключей RSA 2048 бит и шифрует строку открытым ключом:

```php
<?php
use Bitrix\Main\Security\PublicKeyCipher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$keyPair = openssl_pkey_new(['private_key_bits' => 2048, 'private_key_type' => OPENSSL_KEYTYPE_RSA]);
$details = openssl_pkey_get_details($keyPair);

$cipher = new PublicKeyCipher();
$encrypted = $cipher->encrypt('demo_data', $details['key']);

echo strlen(base64_decode($encrypted));
```

Код выведет `256`.

**Пример.** Код шифрует строку длиннее одного куска и расшифровывает ее закрытым ключом:

```php
<?php
use Bitrix\Main\Security\PublicKeyCipher;
use Bitrix\Main\Security\PrivateKeyCipher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$keyPair = openssl_pkey_new(['private_key_bits' => 2048, 'private_key_type' => OPENSSL_KEYTYPE_RSA]);
openssl_pkey_export($keyPair, $privateKey);
$details = openssl_pkey_get_details($keyPair);

$data = str_repeat('a', 300);
$publicCipher = new PublicKeyCipher();
$privateCipher = new PrivateKeyCipher();

$encrypted = $publicCipher->encrypt($data, $details['key']);

echo strlen(base64_decode($encrypted)) . ' ';
echo $privateCipher->decrypt($encrypted, $privateKey) === $data ? 'ok' : 'fail';
```

Код выведет `512 ok`.

## Смотрите также

- [Расшифровать данные](decrypt.md)
- [AsymmetricCipher — основа асимметричного шифрования](index.md)
