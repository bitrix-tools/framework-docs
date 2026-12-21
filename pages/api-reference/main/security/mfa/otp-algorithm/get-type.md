---
title: Получить тип алгоритма OtpAlgorithm::getType
description: Метод OtpAlgorithm::getType возвращает тип алгоритма одноразовых паролей — hotp по счетчику или totp по времени.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OtpAlgorithm::getType` возвращает тип алгоритма. Тип различает пароли по счетчику и по времени, а также попадает в адрес приложения.

Сигнатура метода в классе `Bitrix\Main\Security\Mfa\OtpAlgorithm`:

```php
public function getType()
```

## Возвращаемое значение

Метод возвращает тип алгоритма строкой:

| Значение | Алгоритм |
| --- | --- |
| `hotp` | `HotpAlgorithm`, пароль по счетчику |
| `totp` | `TotpAlgorithm`, пароль по времени |
| `undefined` | Базовый класс: наследник тип не задал |

## Особенности

- Тип задан статическим свойством класса-наследника, поэтому метод возвращает тип наследника, а не базового класса.
- В адресе приложения тип стоит между схемой и подписью: `otpauth://<тип>/…`. Адрес собирает [generateUri](generate-uri.md).

## Примеры

**Пример.** Код выводит тип обоих алгоритмов ядра:

```php
<?php
use Bitrix\Main\Security\Mfa\HotpAlgorithm;
use Bitrix\Main\Security\Mfa\TotpAlgorithm;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo (new HotpAlgorithm())->getType() . PHP_EOL;
echo (new TotpAlgorithm())->getType();
```

Код выведет:

```text
hotp
totp
```

## Смотрите также

- [OtpAlgorithm::generateUri](generate-uri.md)
