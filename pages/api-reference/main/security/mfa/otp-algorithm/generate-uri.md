---
title: Собрать адрес для OTP-приложения OtpAlgorithm::generateUri
description: Метод OtpAlgorithm::generateUri собирает адрес otpauth для подключения OTP-приложения — с секретом в Base32, хеш-функцией и числом цифр.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OtpAlgorithm::generateUri` собирает адрес, по которому OTP-приложение подключит устройство пользователя. Формат адреса описан в KeyUriFormat: приложение читает из него тип алгоритма, секрет, хеш-функцию и число цифр кода.

Сигнатура метода в классе `Bitrix\Main\Security\Mfa\OtpAlgorithm`:

```php
public function generateUri($label, array $opts = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| label\* | `string` | Задает подпись устройства, обычно адрес почты или имя пользователя. В адресе кодируется функцией `rawurlencode` |
| opts | `array` | Задает дополнительные параметры адреса. По умолчанию — пустой массив. Метод добавляет к ним `algorithm` и `digits` |

## Возвращаемое значение

Метод возвращает адрес вида `otpauth://<тип>/<подпись>?secret=<Base32>&algorithm=<хеш>&digits=<цифр>`. Параметр `secret` идет первым, остальные — в алфавитном порядке.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Секретный ключ не задан, и кодирование в Base32 получает `null` вместо строки |

## Особенности

- Секрет кодируется в Base32 методом `Base32::encode`. Страница класса — [Base32](../../../text/base32/index.md).
- Хеш-функция в адресе записана прописными буквами: `SHA1`, `SHA256`. Некоторые приложения читают ее только в таком виде.
- `secret` стоит первым не случайно: часть приложений требует именно такого порядка параметров.
- Дополнительные параметры из `opts` сортируются по имени. Параметр с именем `secret` переопределить нельзя.
- Реализации добавляют свои параметры: `HotpAlgorithm` — `counter`, `TotpAlgorithm` — `period`.

## Примеры

**Пример.** Код собирает адрес для `HotpAlgorithm`:

```php
<?php
use Bitrix\Main\Security\Mfa\HotpAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new HotpAlgorithm();
$algorithm->setSecret('12345678901234567890');

echo $algorithm->generateUri('demo@example.ru');
```

Код выведет `otpauth://hotp/demo%40example.ru?secret=GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ&algorithm=SHA1&counter=1&digits=6`.

**Пример.** Адрес для `TotpAlgorithm`:

```php
<?php
use Bitrix\Main\Security\Mfa\TotpAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new TotpAlgorithm();
$algorithm->setSecret('12345678901234567890');

echo $algorithm->generateUri('demo@example.ru');
```

Код выведет `otpauth://totp/demo%40example.ru?secret=GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ&algorithm=SHA1&digits=6&period=30`.

## Смотрите также

- [OtpAlgorithm::getSecret](get-secret.md)
- [Base32](../../../text/base32/index.md)
