---
title: Проверить подпись Signer::validate
description: Метод Signer::validate проверяет подпись, которую передали отдельно от строки, и возвращает true или false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Signer::validate` проверяет подпись, которую передали отдельно от строки. Такую подпись возвращает [getSignature](get-signature.md). В отличие от [unsign](unsign.md), метод не разбирает подписанную строку и при несовпадении подписи возвращает `false`, а не выбрасывает исключение.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\Signer`:

```php
public function validate($value, $signature, $salt = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку, подпись которой нужно проверить |
| signature\* | `string` | Задает подпись — шестнадцатеричную строку |
| salt | `string` или `null` | Задает соль, с которой строку подписали. По умолчанию — `null`, подпись без соли |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `true`, если подпись совпала. Метод возвращает `false`, если подпись не совпала или `value` либо `signature` не строка.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Security\Sign\BadSignatureException` | Соль не подходит под формат, в том числе пустая строка. Сообщение — `Malformed salt, only [a-zA-Z0-9_.-]{3,50} characters are acceptable` |
| `Bitrix\Main\Security\Sign\BadSignatureException` | Подпись содержит символы, кроме `0-9`, `a-f`, `A-F`. Сообщение — `Signature must be hexadecimal string` |

## Особенности

Метод выбрасывает исключение для подписи с нешестнадцатеричными символами, хотя для неверной подписи возвращает `false`. Если подпись приходит от клиента, перехватывайте `BadSignatureException` или проверяйте ее формат до вызова.

Регистр шестнадцатеричных символов не важен. Подпись в верхнем регистре тоже проходит проверку.

## Примеры

**Пример.** Код проверяет верную подпись, неверную шестнадцатеричную подпись и подпись с недопустимыми символами:

```php
<?php
use Bitrix\Main\Security\Sign\BadSignatureException;
use Bitrix\Main\Security\Sign\Signer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer = new Signer();
$signature = $signer->getSignature('kg');

var_dump($signer->validate('kg', $signature));
var_dump($signer->validate('kg', 'abcd'));

try
{
    $signer->validate('kg', 'zz');
}
catch (BadSignatureException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет:

```text
bool(true)
bool(false)
Signature must be hexadecimal string
```

## Смотрите также

- [Signer::getSignature](get-signature.md)
- [Signer::unsign](unsign.md)
