---
title: Context — контекст авторизации пользователя
description: Класс Bitrix\Main\Authentication\Context хранит, как пользователь вошел на сайт — способ входа, приложение, второй фактор, внешний источник. Текущий контекст возвращает метод $USER->getContext().
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Authentication`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Context` хранит сведения о том, как пользователь вошел на сайт. В нем есть идентификатор пользователя, способ входа, приложение, по паролю которого он вошел, и признак двухэтапной авторизации. Ядро создает контекст при входе, передает его в метод `CUser::Authorize` и сохраняет в сессии.

Класс нужен в двух задачах:

- прочитать, как вошел текущий пользователь, — метод `$USER->getContext()` возвращает контекст текущей сессии,
- авторизовать пользователя из своего кода и указать способ входа — метод `$USER->Authorize` принимает заполненный контекст.

Методы `set*` возвращают тот же объект, поэтому их вызывают цепочкой. Методы `set*` меняют только объект. Контекст в сессию ядро записывает при авторизации.

Обработчик события `OnAfterUserAuthorize` модуля `main` получает контекст в ключе `context` массива параметров. Обработчик события `OnUserLogin` получает тот же массив вторым аргументом.

**Пример.** Код проверяет, что текущий пользователь вошел по паролю приложения, и выводит идентификатор приложения:

```php
<?php
use Bitrix\Main\Authentication\Method;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$context = $USER->getContext();

if ($context->getMethod() === Method::AppPassword)
{
    echo 'Application: ' . $context->getApplicationId();
}
else
{
    echo 'Method: ' . $context->getMethod()->value;
}
```

Для гостя код выведет:

```text
Method: unspecified
```

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getUserId](get-user-id.md) | Возвращает идентификатор пользователя | |
| [setUserId](set-user-id.md) | Задает идентификатор пользователя | |
| [getPreviousUserId](get-previous-user-id.md) | Возвращает идентификатор пользователя, который вошел под другим пользователем | |
| [setPreviousUserId](set-previous-user-id.md) | Задает идентификатор пользователя, который входит под другим пользователем | |
| [getMethod](get-method.md) | Возвращает способ входа | |
| [setMethod](set-method.md) | Задает способ входа | |
| [getApplicationId](get-application-id.md) | Возвращает идентификатор приложения, по паролю которого вошел пользователь | |
| [setApplicationId](set-application-id.md) | Задает идентификатор приложения | |
| [getApplicationPasswordId](get-application-password-id.md) | Возвращает идентификатор пароля приложения | |
| [setApplicationPasswordId](set-application-password-id.md) | Задает идентификатор пароля приложения | |
| [isOtpUsed](is-otp-used.md) | Проверяет, что при входе пользователь ввел одноразовый пароль двухэтапной авторизации | |
| [setOtpUsed](set-otp-used.md) | Задает признак входа с одноразовым паролем | |
| [getStoredAuthId](get-stored-auth-id.md) | Возвращает идентификатор сохраненной авторизации | |
| [setStoredAuthId](set-stored-auth-id.md) | Задает идентификатор сохраненной авторизации | |
| [getHitAuthId](get-hit-auth-id.md) | Возвращает идентификатор хеша для входа на хит | |
| [setHitAuthId](set-hit-auth-id.md) | Задает идентификатор хеша для входа на хит | |
| [getRequestId](get-request-id.md) | Возвращает идентификатор запроса, в котором пользователь вошел | |
| [setRequestId](set-request-id.md) | Задает идентификатор запроса | |
| [getExternalAuthId](get-external-auth-id.md) | Возвращает код внешнего источника авторизации | |
| [setExternalAuthId](set-external-auth-id.md) | Задает код внешнего источника авторизации | |
| [getExternalId](get-external-id.md) | Возвращает идентификатор пользователя во внешнем источнике | |
| [setExternalId](set-external-id.md) | Задает идентификатор пользователя во внешнем источнике | |

Класс реализует интерфейс `JsonSerializable`.

## Значения по умолчанию {#defaults}

Новый объект `new Context()` не содержит данных. Методы чтения возвращают значения:

- [getUserId](get-user-id.md) и [getPreviousUserId](get-previous-user-id.md) — `0`,
- [getMethod](get-method.md) — `Method::Unspecified`,
- [isOtpUsed](is-otp-used.md) — `false`,
- остальные методы чтения — `null`.

## Смотрите также

- [Method](../method/index.md)
- [ApplicationManager](../application-manager/index.md)
- [ShortCode](../short-code/index.md)
