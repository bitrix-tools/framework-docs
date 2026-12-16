---
title: Задать идентификатор хеша для входа на хит Context::setHitAuthId
description: Метод Context::setHitAuthId задает идентификатор хеша, по которому пользователь входит методом CUser::LoginHitByHash, и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setHitAuthId` задает идентификатор хеша, по которому входит пользователь. Метод `CUser::LoginHitByHash` вызывает его вместе с `setMethod(Method::HitHash)`.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function setHitAuthId(?int $hitAuthId): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| hitAuthId\* | `int`, `null` | Идентификатор хеша для входа на хит. Значение `null` очищает идентификатор |

## Возвращаемое значение

Метод возвращает тот же объект `Context`.

## Примеры

**Пример.** Код переносит идентификатор хеша для входа на хит из контекста текущей сессии в новый контекст:

```php
<?php
use Bitrix\Main\Authentication\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$current = $USER->getContext();

$context = (new Context())
    ->setUserId($current->getUserId())
    ->setHitAuthId($current->getHitAuthId())
    ->setMethod($current->getMethod())
;

var_dump($context->getHitAuthId());
```

## Смотрите также

- [Context::getHitAuthId](get-hit-auth-id.md)
- [Context::setStoredAuthId](set-stored-auth-id.md)
