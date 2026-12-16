---
title: Получить идентификатор пользователя Context::getUserId
description: Метод Context::getUserId возвращает идентификатор пользователя из контекста авторизации или 0, если идентификатор не задан.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getUserId` возвращает идентификатор пользователя, который вошел на сайт.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function getUserId(): int
```

## Возвращаемое значение

Метод возвращает идентификатор пользователя `int`. Если идентификатор не задан, метод возвращает `0`.

## Примеры

**Пример.** Код выводит идентификатор пользователя из контекста текущей сессии:

```php
<?php
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

echo $USER->getContext()->getUserId();
```

Для гостя код выведет `0`.

## Смотрите также

- [Context::setUserId](set-user-id.md)
- [Context::getPreviousUserId](get-previous-user-id.md)
