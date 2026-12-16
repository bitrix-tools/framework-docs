---
title: Получить идентификатор сохраненной авторизации Context::getStoredAuthId
description: Метод Context::getStoredAuthId возвращает идентификатор сохраненной авторизации, по которой пользователь вошел, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getStoredAuthId` возвращает идентификатор сохраненной авторизации, по которой пользователь вошел. Сохраненную авторизацию проверяют методы `CUser::LoginByCookies` и `CUser::LoginByHash`, например когда пользователь выбрал «Запомнить меня» при прошлом входе. Способ входа в этом случае — `Method::Cookie`.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function getStoredAuthId(): ?int
```

## Возвращаемое значение

Метод возвращает идентификатор `int`. Если пользователь вошел без сохраненной авторизации, метод возвращает `null`.

## Примеры

**Пример.** Код выводит идентификатор сохраненной авторизации текущего пользователя:

```php
<?php
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$storedAuthId = $USER->getContext()->getStoredAuthId();

echo $storedAuthId ?? 'Logged in without stored authorization';
```

## Смотрите также

- [Context::setStoredAuthId](set-stored-auth-id.md)
- [Context::getHitAuthId](get-hit-auth-id.md)
