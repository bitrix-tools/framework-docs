---
title: Получить идентификатор хеша для входа на хит Context::getHitAuthId
description: Метод Context::getHitAuthId возвращает идентификатор хеша, по которому пользователь вошел методом CUser::LoginHitByHash, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getHitAuthId` возвращает идентификатор хеша, по которому пользователь вошел методом `CUser::LoginHitByHash`. Способ входа в этом случае — `Method::HitHash`.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function getHitAuthId(): ?int
```

## Возвращаемое значение

Метод возвращает идентификатор хеша `int`. Если пользователь вошел другим способом, метод возвращает `null`.

## Примеры

**Пример.** Код проверяет, что текущий пользователь вошел по хешу хита:

```php
<?php
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$hitAuthId = $USER->getContext()->getHitAuthId();

if ($hitAuthId !== null)
{
    echo 'Logged in by hit hash ' . $hitAuthId;
}
```

## Смотрите также

- [Context::setHitAuthId](set-hit-auth-id.md)
- [Context::getStoredAuthId](get-stored-auth-id.md)
