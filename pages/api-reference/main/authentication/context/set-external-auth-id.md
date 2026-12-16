---
title: Задать код внешнего источника Context::setExternalAuthId
description: Метод Context::setExternalAuthId задает код внешнего источника авторизации и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setExternalAuthId` задает код внешнего источника авторизации, через который входит пользователь. Вызывайте его вместе с `setMethod(Method::External)` и [setExternalId](set-external-id.md).

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function setExternalAuthId(?string $externalAuthId): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| externalAuthId\* | `string`, `null` | Код внешнего источника авторизации. Значение `null` очищает код |

## Возвращаемое значение

Метод возвращает тот же объект `Context`.

## Примеры

**Пример.** Модуль входа через внешнюю систему `demo_sso` авторизует пользователя с идентификатором `1`:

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
    echo $USER->getContext()->getExternalAuthId();
}
```

Код выведет:

```text
demo_sso
```

## Смотрите также

- [Context::getExternalAuthId](get-external-auth-id.md)
- [Context::setExternalId](set-external-id.md)
