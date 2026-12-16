---
title: Получить внешний идентификатор пользователя Context::getExternalId
description: Метод Context::getExternalId возвращает идентификатор пользователя во внешнем источнике авторизации или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getExternalId` возвращает идентификатор пользователя во внешнем источнике авторизации, например в социальной сети. Значение задает код, который авторизовал пользователя, методом [setExternalId](set-external-id.md).

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function getExternalId(): ?string
```

## Возвращаемое значение

Метод возвращает идентификатор `string`. Если идентификатор не задан, метод возвращает `null`.

## Примеры

**Пример.** Код выводит внешний идентификатор текущего пользователя:

```php
<?php
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

echo $USER->getContext()->getExternalId() ?? 'No external ID';
```

## Смотрите также

- [Context::setExternalId](set-external-id.md)
- [Context::getExternalAuthId](get-external-auth-id.md)
