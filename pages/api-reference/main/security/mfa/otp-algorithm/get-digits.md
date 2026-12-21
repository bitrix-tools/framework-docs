---
title: Получить число цифр кода OtpAlgorithm::getDigits
description: Метод OtpAlgorithm::getDigits возвращает длину одноразового пароля в цифрах. По умолчанию это шесть цифр.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OtpAlgorithm::getDigits` возвращает длину одноразового пароля — число цифр в коде.

Сигнатура метода в классе `Bitrix\Main\Security\Mfa\OtpAlgorithm`:

```php
public function getDigits()
```

## Возвращаемое значение

Метод возвращает число цифр целым числом. В базовом классе это `6`.

## Особенности

- Значение задает длину пароля в [generateOTP](generate-otp.md): короткий пароль дополняется нулями слева.
- Значение попадает в адрес приложения параметром `digits`: его записывает [generateUri](generate-uri.md).
- Наследники в ядре значение не меняют.

## Примеры

**Пример.** Код выводит число цифр и пароль такой длины:

```php
<?php
use Bitrix\Main\Security\Mfa\HotpAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new HotpAlgorithm();
$algorithm->setSecret('12345678901234567890');

echo $algorithm->getDigits() . PHP_EOL;
echo $algorithm->generateOTP(0);
```

Код выведет:

```text
6
755224
```

## Смотрите также

- [OtpAlgorithm::generateOTP](generate-otp.md)
