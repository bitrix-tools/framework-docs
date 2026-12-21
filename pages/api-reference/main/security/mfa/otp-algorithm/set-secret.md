---
title: Задать секретный ключ OtpAlgorithm::setSecret
description: Метод OtpAlgorithm::setSecret задает двоичный секретный ключ и переключает хеш-функцию на sha256, если ключ длиннее 25 байт.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OtpAlgorithm::setSecret` задает секретный ключ, от которого алгоритм считает одноразовые пароли. Ключ хранится в двоичном виде и должен совпадать с ключом на устройстве пользователя.

Сигнатура метода в классе `Bitrix\Main\Security\Mfa\OtpAlgorithm`:

```php
public function setSecret($secret)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| secret\* | `string` | Задает секретный ключ двоичной строкой |

## Возвращаемое значение

Метод возвращает объект алгоритма, поэтому вызов можно продолжать цепочкой, например `$algorithm->setSecret($secret)->generateOTP(0)`.

## Особенности

- Если ключ длиннее 25 байт, метод переключает хеш-функцию на `sha256`. Это совместимость с аппаратными ключами на 256 бит: у них другая длина ключа.
- Смена хеш-функции меняет коды и адрес для приложения: в адресе параметр `algorithm` станет `SHA256`.
- Метод не проверяет, что ключ непустой и что его длина подходит алгоритму.

## Примеры

**Пример.** Код задает короткий и длинный ключи и показывает смену хеш-функции:

```php
<?php
use Bitrix\Main\Security\Mfa\HotpAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$short = new HotpAlgorithm();
$short->setSecret('12345678901234567890');
echo $short->getDigest() . PHP_EOL;

$long = new HotpAlgorithm();
$long->setSecret(str_repeat('k', 32));
echo $long->getDigest() . PHP_EOL;
```

Код выведет:

```text
sha1
sha256
```

## Смотрите также

- [OtpAlgorithm::getSecret](get-secret.md)
- [OtpAlgorithm::getDigest](get-digest.md)
