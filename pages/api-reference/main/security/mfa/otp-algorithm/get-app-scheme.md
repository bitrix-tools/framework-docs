---
title: Получить схему адреса OtpAlgorithm::getAppScheme
description: Метод OtpAlgorithm::getAppScheme возвращает схему адреса для OTP-приложения. По умолчанию это otpauth.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OtpAlgorithm::getAppScheme` возвращает схему адреса, по которой OTP-приложение открывает подключение устройства.

Сигнатура метода в классе `Bitrix\Main\Security\Mfa\OtpAlgorithm`:

```php
public function getAppScheme()
```

## Возвращаемое значение

Метод возвращает схему адреса строкой. В базовом классе это `otpauth`.

## Особенности

- Схема — первая часть адреса приложения: `otpauth://…`. Остальной адрес собирает [generateUri](generate-uri.md).
- Наследники в ядре схему не меняют.

## Примеры

**Пример.** Код выводит схему и начало адреса приложения:

```php
<?php
use Bitrix\Main\Security\Mfa\HotpAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new HotpAlgorithm();
$algorithm->setSecret('12345678901234567890');

echo $algorithm->getAppScheme() . PHP_EOL;
echo strtok($algorithm->generateUri('demo@example.ru'), '?');
```

Код выведет:

```text
otpauth
otpauth://hotp/demo%40example.ru
```

## Смотрите также

- [OtpAlgorithm::generateUri](generate-uri.md)
