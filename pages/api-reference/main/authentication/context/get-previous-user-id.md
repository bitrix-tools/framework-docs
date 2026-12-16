---
title: Получить предыдущего пользователя Context::getPreviousUserId
description: Метод Context::getPreviousUserId возвращает идентификатор пользователя, который вошел под другим пользователем методом CUser::LoginAs.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getPreviousUserId` возвращает идентификатор пользователя, который вошел под другим пользователем. Метод `CUser::LoginAs` записывает в контекст идентификатор пользователя, который был авторизован до вызова, а способ входа — `Method::LoginAs`.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function getPreviousUserId(): int
```

## Возвращаемое значение

Метод возвращает идентификатор пользователя `int`. Если идентификатор не задан, метод возвращает `0`.

## Примеры

**Пример.** Код проверяет, что текущий пользователь вошел под другим пользователем, и выводит оба идентификатора:

```php
<?php
use Bitrix\Main\Authentication\Method;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$context = $USER->getContext();

if ($context->getMethod() === Method::LoginAs)
{
    echo 'User ' . $context->getPreviousUserId() . ' works as user ' . $context->getUserId();
}
```

## Смотрите также

- [Context::setPreviousUserId](set-previous-user-id.md)
- [Context::getMethod](get-method.md)
