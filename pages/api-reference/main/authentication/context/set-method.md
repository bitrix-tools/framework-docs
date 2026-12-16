---
title: Задать способ входа Context::setMethod
description: Метод Context::setMethod задает способ входа пользователя значением перечисления Method и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setMethod` задает способ, которым пользователь входит на сайт. Укажите способ, если авторизуете пользователя из своего кода. По нему другие модули отличают обычный вход от входа по паролю приложения или под другим пользователем.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function setMethod(Method $method): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| method\* | [Method](../method/index.md) | Способ входа |

## Возвращаемое значение

Метод возвращает тот же объект `Context`.

## Примеры

**Пример.** Модуль входа через внешнюю систему авторизует пользователя с идентификатором `1` и указывает способ `Method::External`:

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
    echo $USER->getContext()->getMethod()->value;
}
```

Код выведет:

```text
external
```

## Смотрите также

- [Context::getMethod](get-method.md)
- [Method](../method/index.md)
