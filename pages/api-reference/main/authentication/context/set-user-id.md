---
title: Задать идентификатор пользователя Context::setUserId
description: Метод Context::setUserId задает идентификатор пользователя в контексте авторизации и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setUserId` задает идентификатор пользователя, которого авторизуют. Метод `$USER->Authorize` авторизует пользователя с этим идентификатором.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function setUserId(?int $userId): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int`, `null` | Идентификатор пользователя. Значение `null` очищает идентификатор, после этого [getUserId](get-user-id.md) вернет `0` |

## Возвращаемое значение

Метод возвращает тот же объект `Context`.

## Примеры

**Пример.** Код авторизует пользователя с идентификатором `1` после входа через внешнюю систему:

```php
<?php
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\Authentication\Method;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$context = (new Context())
    ->setUserId(1)
    ->setMethod(Method::External)
;

if ($USER->Authorize($context))
{
    echo 'User ' . $USER->getContext()->getUserId() . ' is authorized';
}
```

Код выведет:

```text
User 1 is authorized
```

## Смотрите также

- [Context::getUserId](get-user-id.md)
- [Context::setMethod](set-method.md)
