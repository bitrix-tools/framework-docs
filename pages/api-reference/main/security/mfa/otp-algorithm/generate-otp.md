---
title: Сгенерировать одноразовый пароль OtpAlgorithm::generateOTP
description: Метод OtpAlgorithm::generateOTP считает одноразовый пароль по счетчику алгоритмом HOTP из RFC 4226 и возвращает строку цифр нужной длины.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OtpAlgorithm::generateOTP` считает одноразовый пароль для заданного счетчика. Расчет следует алгоритму HOTP из RFC 4226: HMAC от счетчика, усечение и остаток от деления на десять в степени числа цифр.

Сигнатура метода в классе `Bitrix\Main\Security\Mfa\OtpAlgorithm`:

```php
public function generateOTP($counter)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| counter\* | `string` или `int` | Задает счетчик. Значение должно быть неотрицательным целым числом |

## Возвращаемое значение

Метод возвращает пароль строкой из цифр. Длина — [число цифр алгоритма](get-digits.md), короткое значение дополняется нулями слева.

## Особенности

- Хеш-функцию задает [getDigest](get-digest.md): по умолчанию `sha1`, для ключа длиннее 25 байт — `sha256`.
- Метод считает пароль по счетчику, а не по времени. Для пароля по времени `TotpAlgorithm` сначала переводит метку времени в счетчик.
- Секретный ключ должен быть задан методом [setSecret](set-secret.md): без ключа HMAC считается с пустой строкой.
- Детерминированность: при одном ключе и одном счетчике пароль всегда одинаковый.

## Примеры

**Пример.** Код считает пароли по тестовому вектору RFC 4226 — ключ `12345678901234567890`, счетчики 0 и 1:

```php
<?php
use Bitrix\Main\Security\Mfa\HotpAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new HotpAlgorithm();
$algorithm->setSecret('12345678901234567890');

echo $algorithm->generateOTP(0) . PHP_EOL;
echo $algorithm->generateOTP(1);
```

Код выведет:

```text
755224
287082
```

## Смотрите также

- [OtpAlgorithm::getDigits](get-digits.md)
- [OtpAlgorithm::getDigest](get-digest.md)
- [OtpAlgorithm::verify](verify.md)
