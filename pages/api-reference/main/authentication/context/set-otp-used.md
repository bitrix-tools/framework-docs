---
title: Задать признак входа с одноразовым паролем Context::setOtpUsed
description: Метод Context::setOtpUsed задает признак, что пользователь ввел одноразовый пароль двухэтапной авторизации, и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setOtpUsed` задает признак, что при входе пользователь ввел одноразовый пароль двухэтапной авторизации. Ставьте признак, только если ваш код сам проверил одноразовый пароль.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function setOtpUsed(bool $otpUsed): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| otpUsed\* | `bool` | Значение `true` — пользователь ввел одноразовый пароль, `false` — не вводил |

## Возвращаемое значение

Метод возвращает тот же объект `Context`.

## Примеры

**Пример.** Код создает контекст пользователя с идентификатором `1`, который подтвердил вход одноразовым паролем:

```php
<?php
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\Authentication\Method;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = (new Context())
    ->setUserId(1)
    ->setMethod(Method::Password)
    ->setOtpUsed(true)
;

var_dump($context->isOtpUsed());
```

Код выведет:

```text
bool(true)
```

## Смотрите также

- [Context::isOtpUsed](is-otp-used.md)
