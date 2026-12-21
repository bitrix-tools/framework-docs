---
title: Получить секретный ключ OtpAlgorithm::getSecret
description: Метод OtpAlgorithm::getSecret возвращает двоичный секретный ключ, которым алгоритм считает пароли.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OtpAlgorithm::getSecret` возвращает секретный ключ, заданный методом [setSecret](set-secret.md). Ключ нужен, чтобы собрать адрес для приложения и посчитать пароль.

Сигнатура метода в классе `Bitrix\Main\Security\Mfa\OtpAlgorithm`:

```php
public function getSecret()
```

## Возвращаемое значение

Метод возвращает секретный ключ двоичной строкой. Пока ключ не задан, возвращается `null`.

## Особенности

- Ключ возвращается в двоичном виде, а не в Base32. Для адреса приложения его кодирует [generateUri](generate-uri.md).
- Метод не копирует ключ, а возвращает хранимое значение.

## Примеры

**Пример.** Код выводит длину ключа и его представление в Base32:

```php
<?php
use Bitrix\Main\Security\Mfa\HotpAlgorithm;
use Bitrix\Main\Text\Base32;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$algorithm = new HotpAlgorithm();
$algorithm->setSecret('12345678901234567890');

echo strlen($algorithm->getSecret()) . PHP_EOL;
echo Base32::encode($algorithm->getSecret());
```

Код выведет:

```text
20
GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ
```

## Смотрите также

- [OtpAlgorithm::setSecret](set-secret.md)
- [Base32](../../../text/base32/index.md)
