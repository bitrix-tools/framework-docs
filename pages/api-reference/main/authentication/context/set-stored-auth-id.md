---
title: Задать идентификатор сохраненной авторизации Context::setStoredAuthId
description: Метод Context::setStoredAuthId задает идентификатор сохраненной авторизации в контексте и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setStoredAuthId` задает идентификатор сохраненной авторизации, по которой входит пользователь. Ядро вызывает его, когда проверяет сохраненную авторизацию в методах `CUser::LoginByCookies` и `CUser::LoginByHash`.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function setStoredAuthId(?int $storedAuthId): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| storedAuthId\* | `int`, `null` | Идентификатор сохраненной авторизации. Значение `null` очищает идентификатор |

## Возвращаемое значение

Метод возвращает тот же объект `Context`.

## Особенности

Если идентификатор больше нуля, метод `CUser::Authorize` обновляет дату и IP-адрес этой сохраненной авторизации, а не создает новую. Так происходит, когда `Authorize` сохраняет авторизацию — с флагом «Запомнить меня» или при включенной авторизации на нескольких сайтах.

## Примеры

**Пример.** Код переносит идентификаторы сохраненной авторизации и хеша для входа на хит из контекста текущей сессии в новый контекст:

```php
<?php
use Bitrix\Main\Authentication\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$current = $USER->getContext();

$context = (new Context())
    ->setUserId($current->getUserId())
    ->setStoredAuthId($current->getStoredAuthId())
    ->setHitAuthId($current->getHitAuthId())
;

var_dump($context->getStoredAuthId());
```

## Смотрите также

- [Context::getStoredAuthId](get-stored-auth-id.md)
- [Context::setHitAuthId](set-hit-auth-id.md)
