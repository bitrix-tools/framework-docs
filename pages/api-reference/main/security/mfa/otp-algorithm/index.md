---
title: OtpAlgorithm — основа алгоритма одноразовых паролей
description: Абстрактный класс Bitrix\Main\Security\Mfa\OtpAlgorithm задает методы алгоритма одноразовых паролей — проверку кода, параметры синхронизации и адрес для приложения.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Security\Mfa`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `OtpAlgorithm` — основа для алгоритма одноразовых паролей. В ядре от него наследуют два алгоритма: `HotpAlgorithm` считает код по счетчику и имеет тип `hotp`, `TotpAlgorithm` — по времени и имеет тип `totp`. Оба лежат в `Bitrix\Main\Security\Mfa`.

Класс описывает общее у алгоритмов: секретный ключ, хеш-функцию, число цифр кода, схему адреса для приложения и расчет кода по счетчику. Проверку кода и параметры синхронизации задают наследники.

Как устроена двухэтапная авторизация и чем алгоритмы отличаются для пользователя, описано в статье [Двухэтапная авторизация](../../../../../security/two-factor-auth.md). Синхронизация устройства — в разделе [Синхронизировать устройство](../../../../../security/two-factor-auth.md#device-sync).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [verify](verify.md) | Проверяет код пользователя | |
| [getSyncParameters](get-sync-parameters.md) | Возвращает параметры синхронизации по двум кодам | |
| [isTwoCodeRequired](is-two-code-required.md) | Сообщает, нужны ли два кода для синхронизации | |
| [setSecret](set-secret.md) | Задает секретный ключ | |
| [getSecret](get-secret.md) | Возвращает секретный ключ | |
| [generateUri](generate-uri.md) | Собирает адрес для OTP-приложения | |
| [generateOTP](generate-otp.md) | Считает одноразовый пароль по счетчику | |
| [getDigest](get-digest.md) | Возвращает хеш-функцию | |
| [getDigits](get-digits.md) | Возвращает число цифр кода | |
| [getType](get-type.md) | Возвращает тип алгоритма | |
| [getAppScheme](get-app-scheme.md) | Возвращает схему адреса приложения | |

## Наследование {#inheritance}

Класс абстрактный, родителя нет. В ядре от него наследуют `HotpAlgorithm` и `TotpAlgorithm`.

## Как написать свой алгоритм {#extend}

Наследник реализует два абстрактных метода:

- [verify](verify.md) — проверяет введенный код и возвращает результат вместе с новыми параметрами пользователя;
- [getSyncParameters](get-sync-parameters.md) — подбирает параметры синхронизации по кодам пользователя.

Остальные методы класс реализует сам. Наследник может их переопределить: `HotpAlgorithm` и `TotpAlgorithm` переопределяют [generateUri](generate-uri.md), чтобы добавить свои параметры адреса.

## Особенности

- Значения по умолчанию: хеш-функция `sha1`, шесть цифр кода, схема адреса `otpauth`, для синхронизации нужны два кода.
- Класс хранит секретный ключ в двоичном виде. Метод [setSecret](set-secret.md) переключает хеш-функцию на `sha256`, если ключ длиннее 25 байт.

**Пример.** Код считает пароли алгоритмом `HotpAlgorithm` по счетчику:

```php
<?php
use Bitrix\Main\Security\Mfa\HotpAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new HotpAlgorithm();
$algorithm->setSecret('12345678901234567890');

echo $algorithm->getType() . PHP_EOL;
echo $algorithm->getDigits() . PHP_EOL;
echo $algorithm->generateOTP(0) . PHP_EOL;
echo $algorithm->generateOTP(1) . PHP_EOL;
```

Код выведет:

```text
hotp
6
755224
287082
```

## Смотрите также

- [Двухэтапная авторизация](../../../../../security/two-factor-auth.md)
- [Base32](../../../text/base32/index.md)
