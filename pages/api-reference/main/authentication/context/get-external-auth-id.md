---
title: Получить код внешнего источника Context::getExternalAuthId
description: Метод Context::getExternalAuthId возвращает код внешнего источника авторизации, через который вошел пользователь, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getExternalAuthId` возвращает код внешнего источника авторизации, через который вошел пользователь, например код социальной сети. Значение задает код, который авторизовал пользователя, методом [setExternalAuthId](set-external-auth-id.md).

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function getExternalAuthId(): ?string
```

## Возвращаемое значение

Метод возвращает код источника `string`. Если код не задан, метод возвращает `null`.

## Примеры

**Пример.** Код выводит источник и внешний идентификатор пользователя, если он вошел через внешний источник:

```php
<?php
use Bitrix\Main\Authentication\Method;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$context = $USER->getContext();

if ($context->getMethod() === Method::External)
{
    echo $context->getExternalAuthId() . ': ' . $context->getExternalId();
}
```

## Смотрите также

- [Context::setExternalAuthId](set-external-auth-id.md)
- [Context::getExternalId](get-external-id.md)
