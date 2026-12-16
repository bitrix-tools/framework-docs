---
title: Проверить вход с одноразовым паролем Context::isOtpUsed
description: Метод Context::isOtpUsed проверяет, что при входе пользователь ввел одноразовый пароль двухэтапной авторизации.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::isOtpUsed` проверяет, что при входе пользователь ввел одноразовый пароль двухэтапной авторизации. Признак ставят методы `CUser::Login`, если передан одноразовый пароль, и `CUser::LoginByOtp`.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function isOtpUsed(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если пользователь ввел одноразовый пароль. Иначе метод возвращает `false`.

## Примеры

**Пример.** Код разрешает действие, только если пользователь вошел с одноразовым паролем:

```php
<?php
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

if ($USER->IsAuthorized() && $USER->getContext()->isOtpUsed())
{
    echo 'Second factor is confirmed';
}
else
{
    echo 'Log in with a one-time password';
}
```

## Смотрите также

- [Context::setOtpUsed](set-otp-used.md)
- [Context::getMethod](get-method.md)
