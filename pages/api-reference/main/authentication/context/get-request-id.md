---
title: Получить идентификатор запроса Context::getRequestId
description: Метод Context::getRequestId возвращает идентификатор запроса, в котором пользователь вошел, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getRequestId` возвращает идентификатор запроса, в котором пользователь вошел. Метод `CUser::Authorize` заполняет его, если веб-сервер передал идентификатор запроса.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function getRequestId(): ?string
```

## Возвращаемое значение

Метод возвращает идентификатор запроса `string`. Если идентификатор не задан, метод возвращает `null`.

## Примеры

**Пример.** Код выводит идентификатор запроса, в котором вошел текущий пользователь:

```php
<?php
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

echo $USER->getContext()->getRequestId() ?? 'No request ID';
```

## Смотрите также

- [Context::setRequestId](set-request-id.md)
