---
title: Задать внешний идентификатор пользователя Context::setExternalId
description: Метод Context::setExternalId задает идентификатор пользователя во внешнем источнике авторизации и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setExternalId` задает идентификатор пользователя во внешнем источнике авторизации. Вызывайте его вместе с [setExternalAuthId](set-external-auth-id.md) и `setMethod(Method::External)`.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function setExternalId(?string $externalId): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| externalId\* | `string`, `null` | Идентификатор пользователя во внешнем источнике. Значение `null` очищает идентификатор |

## Возвращаемое значение

Метод возвращает тот же объект `Context`.

## Примеры

**Пример.** Модуль входа через внешнюю систему `demo_sso` авторизует пользователя с идентификатором `1` и передает его внешний идентификатор:

```php
<?php
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\Authentication\Method;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$context = (new Context())
    ->setUserId(1)
    ->setMethod(Method::External)
    ->setExternalAuthId('demo_sso')
    ->setExternalId('employee-1024')
;

if ($USER->Authorize($context))
{
    echo $USER->getContext()->getExternalId();
}
```

Код выведет:

```text
employee-1024
```

## Смотрите также

- [Context::getExternalId](get-external-id.md)
- [Context::setExternalAuthId](set-external-auth-id.md)
