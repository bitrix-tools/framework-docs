---
title: Проверить подпись и срок действия TimeSigner::validate
description: Метод TimeSigner::validate проверяет подпись и срок действия, которые передали отдельно от строки, и возвращает true или false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TimeSigner::validate` проверяет подпись и срок действия, которые передали отдельно от строки. Такую подпись возвращает [getSignature](get-signature.md). В отличие от [unsign](unsign.md), метод при неудачной проверке возвращает `false`, а не выбрасывает исключение.

Сигнатура метода в классе `Bitrix\Main\Security\Sign\TimeSigner`:

```php
public function validate($value, $timestamp, $signature, $salt = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Задает строку, подпись которой нужно проверить |
| timestamp\* | `int` | Задает срок действия, с которым строку подписали, — метку времени Unix |
| signature\* | `string` | Задает подпись — шестнадцатеричную строку |
| salt | `string` или `null` | Задает соль, с которой строку подписали. По умолчанию — `null`, подпись без соли |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `true`, если подпись совпала и срок действия не истек. Иначе — `false`.

## Особенности

- Метод не сообщает причину отказа. Если нужно отличить истекший срок от неверной подписи, вызовите [unsign](unsign.md).
- Для подписи с нешестнадцатеричными символами и для соли неверного формата метод тоже возвращает `false`. Метод [Signer::validate](../signer/validate.md) в этих случаях выбрасывает `BadSignatureException`.
- Регистр шестнадцатеричных символов не важен. Подпись в верхнем регистре тоже проходит проверку.

## Примеры

**Пример.** Код проверяет верную подпись, ту же подпись с измененным сроком и верную подпись, срок которой истек:

```php
<?php
use Bitrix\Main\Security\Sign\TimeSigner;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signer = new TimeSigner();

$expires = time() + 3600;
$signature = $signer->getSignature('kg', $expires);

$expired = time() - 60;
$oldSignature = $signer->getSignature('kg', $expired);

var_dump($signer->validate('kg', $expires, $signature));
var_dump($signer->validate('kg', $expires + 3600, $signature));
var_dump($signer->validate('kg', $expired, $oldSignature));
```

Код выведет:

```text
bool(true)
bool(false)
bool(false)
```

## Смотрите также

- [TimeSigner::getSignature](get-signature.md)
- [TimeSigner::unsign](unsign.md)
- [Signer::validate](../signer/validate.md)
