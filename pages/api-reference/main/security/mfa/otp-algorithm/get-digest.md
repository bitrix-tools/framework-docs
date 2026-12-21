---
title: Получить хеш-функцию OtpAlgorithm::getDigest
description: Метод OtpAlgorithm::getDigest возвращает имя хеш-функции, которой алгоритм считает одноразовый пароль. По умолчанию это sha1.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OtpAlgorithm::getDigest` возвращает хеш-функцию, которой алгоритм считает одноразовый пароль.

Сигнатура метода в классе `Bitrix\Main\Security\Mfa\OtpAlgorithm`:

```php
public function getDigest()
```

## Возвращаемое значение

Метод возвращает имя хеш-функции строкой. По умолчанию — `sha1`. Метод [setSecret](set-secret.md) переключает значение на `sha256`, если ключ длиннее 25 байт.

## Особенности

- Значение попадает в адрес приложения: [generateUri](generate-uri.md) записывает его параметром `algorithm` прописными буквами.
- Метод участвует в расчете пароля: [generateOTP](generate-otp.md) считает HMAC этой хеш-функцией.

## Примеры

**Пример.** Код выводит хеш-функцию для короткого и длинного ключа:

```php
<?php
use Bitrix\Main\Security\Mfa\HotpAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$short = new HotpAlgorithm();
$short->setSecret('12345678901234567890');
echo $short->getDigest() . PHP_EOL;

$long = new HotpAlgorithm();
$long->setSecret(str_repeat('k', 32));
echo $long->getDigest();
```

Код выведет:

```text
sha1
sha256
```

## Смотрите также

- [OtpAlgorithm::generateOTP](generate-otp.md)
- [OtpAlgorithm::getDigits](get-digits.md)
