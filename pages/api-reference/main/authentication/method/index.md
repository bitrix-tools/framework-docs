---
title: Method — способы входа пользователя
description: Перечисление Bitrix\Main\Authentication\Method содержит способы, которыми пользователь входит на сайт. Способ входа текущего пользователя возвращает Context::getMethod.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Authentication`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Перечисление `Method` содержит способы, которыми пользователь входит на сайт. Ядро записывает способ в контекст авторизации методом [Context::setMethod](../context/set-method.md). Метод [Context::getMethod](../context/get-method.md) возвращает способ входа текущего пользователя.

По способу входа код отличает обычный вход от входа по паролю приложения, под другим пользователем или с сайта-контроллера. Например, так можно запретить действие, которое должен выполнить сам пользователь, а не внешняя программа.

Перечисление `Method` объявлено как строковое `enum Method: string`. Строковое значение возвращает свойство `value`, а метод `Method::tryFrom` возвращает значение перечисления по строке.

## Значения {#cases}

| Значение | Строка | Когда ядро записывает значение |
| --- | --- | --- |
| `Unspecified` | `unspecified` | Способ не задан. Значение по умолчанию у нового контекста |
| `Password` | `password` | Пользователь вошел по логину и паролю методом `CUser::Login` |
| `AppPassword` | `appPassword` | Пользователь вошел по паролю приложения из [ApplicationPasswordTable](../application-password-table/index.md) |
| `External` | `external` | Пользователь вошел через внешний источник, например через обработчик события `OnUserLoginExternal` или социальную сеть |
| `LoginAs` | `loginAs` | Пользователь вошел под другим пользователем методом `CUser::LoginAs` |
| `Cookie` | `cookie` | Пользователь вошел по сохраненной авторизации, например по cookie «Запомнить меня» |
| `HitHash` | `hitHash` | Пользователь вошел по хешу методом `CUser::LoginHitByHash` |
| `Registration` | `registration` | Пользователь вошел сразу после регистрации |
| `EmailCode` | `emailCode` | Пользователь вошел по коду из письма. Код создает класс [ShortCode](../short-code/index.md) |
| `PhoneCode` | `phoneCode` | Пользователь вошел по коду подтверждения номера телефона |
| `Controller` | `controller` | Пользователь вошел на сайт с сайта-контроллера |

**Пример.** Код запрещает действие, если пользователь вошел по паролю приложения, под другим пользователем или с сайта-контроллера:

```php
<?php
use Bitrix\Main\Authentication\Method;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$rejected = [Method::AppPassword, Method::LoginAs, Method::Controller];

if (in_array($USER->getContext()->getMethod(), $rejected, true))
{
    echo 'Log in with your own password';
}
else
{
    echo 'Action is allowed';
}
```

**Пример.** Код получает значение перечисления по строке. Для неизвестной строки код подставляет `Method::Unspecified`:

```php
<?php
use Bitrix\Main\Authentication\Method;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$method = Method::tryFrom('appPassword') ?? Method::Unspecified;

var_dump($method === Method::AppPassword);
```

Код выведет:

```text
bool(true)
```

## Смотрите также

- [Context::getMethod](../context/get-method.md)
- [Context::setMethod](../context/set-method.md)
