---
title: Задать предыдущего пользователя Context::setPreviousUserId
description: Метод Context::setPreviousUserId задает идентификатор пользователя, который входит под другим пользователем, и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setPreviousUserId` задает идентификатор пользователя, который входит под другим пользователем. Метод `CUser::LoginAs` вызывает его с идентификатором пользователя, который был авторизован до входа.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function setPreviousUserId(?int $userId): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int`, `null` | Идентификатор пользователя, который входит под другим пользователем. Значение `null` очищает идентификатор, после этого [getPreviousUserId](get-previous-user-id.md) вернет `0` |

## Возвращаемое значение

Метод возвращает тот же объект `Context`.

## Примеры

**Пример.** Код заполняет контекст так же, как метод `CUser::LoginAs`, когда пользователь с идентификатором `1` входит под пользователем с идентификатором `5`:

```php
<?php
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\Authentication\Method;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = (new Context())
    ->setUserId(5)
    ->setPreviousUserId(1)
    ->setMethod(Method::LoginAs)
;

echo $context->getPreviousUserId() . ' -> ' . $context->getUserId();
```

Код выведет:

```text
1 -> 5
```

Чтобы войти под другим пользователем, вызывайте `$USER->LoginAs($userId)`. Метод заполняет контекст, выполняет выход текущего пользователя и авторизует выбранного.

## Смотрите также

- [Context::getPreviousUserId](get-previous-user-id.md)
- [Context::setMethod](set-method.md)
