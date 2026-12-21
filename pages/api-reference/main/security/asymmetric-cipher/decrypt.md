---
title: Расшифровать данные AsymmetricCipher::decrypt
description: Метод AsymmetricCipher::decrypt декодирует строку base64, расшифровывает блоки ключом RSA и возвращает false, если хотя бы один блок не расшифровался.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AsymmetricCipher::decrypt` расшифровывает данные, полученные методом `encrypt`, и возвращает исходную строку. Вызывайте его у готовой реализации, например у `PublicKeyCipher` или `PrivateKeyCipher`.

Сигнатура метода в классе `Bitrix\Main\Security\AsymmetricCipher`:

```php
public function decrypt($data, $key): bool|string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `string` | Задает строку в кодировке `base64`, полученную методом `encrypt` |
| key\* | `string` | Задает ключ RSA того же размера, что при шифровании |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает расшифрованную строку `string` или `false`, если хотя бы один блок расшифровать не удалось. Значение `true` метод не возвращает, несмотря на тип `bool|string`.

## Особенности

Метод вызывает `base64_decode` без строгой проверки, поэтому посторонние символы в строке отбрасываются молча. Затем строка режется на блоки по `bits / 8` байт, для ключа 2048 бит это 256 байт.

Расшифровка сама по себе не доказывает, что ключ верный. Метод возвращает `false`, только если OpenSSL вернул `false` для какого-то блока. При неверном ключе расшифровка часто проходит, и тогда метод вернет мусор, а не `false`. Проверяйте содержимое результата: например, в `Bitrix\Main\Security\W\WWall` после расшифровки проверяют, что строка начинается с `{"`.

Ключ должен быть ключом нужного типа: реализация разбирает его функциями `openssl_get_privatekey` или `openssl_get_publickey`. Если ключ не разбирается, исключение возникает внутри реализации, а не возвращается `false`.

## Примеры

**Пример.** Код шифрует строку открытым ключом и расшифровывает закрытым:

```php
<?php
use Bitrix\Main\Security\PublicKeyCipher;
use Bitrix\Main\Security\PrivateKeyCipher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$keyPair = openssl_pkey_new(['private_key_bits' => 2048, 'private_key_type' => OPENSSL_KEYTYPE_RSA]);
openssl_pkey_export($keyPair, $privateKey);
$details = openssl_pkey_get_details($keyPair);

$encrypted = (new PublicKeyCipher())->encrypt('demo_data', $details['key']);

echo (new PrivateKeyCipher())->decrypt($encrypted, $privateKey);
```

Код выведет `demo_data`.

**Пример.** Код шифрует данные закрытым ключом и расшифровывает открытым — так `WWall` проверяет правила:

```php
<?php
use Bitrix\Main\Security\PublicKeyCipher;
use Bitrix\Main\Security\PrivateKeyCipher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$keyPair = openssl_pkey_new(['private_key_bits' => 2048, 'private_key_type' => OPENSSL_KEYTYPE_RSA]);
openssl_pkey_export($keyPair, $privateKey);
$details = openssl_pkey_get_details($keyPair);

$encrypted = (new PrivateKeyCipher())->encrypt('demo_data', $privateKey);

echo (new PublicKeyCipher())->decrypt($encrypted, $details['key']);
```

Код выведет `demo_data`.

## Смотрите также

- [Зашифровать данные](encrypt.md)
- [AsymmetricCipher — основа асимметричного шифрования](index.md)
