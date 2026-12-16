---
title: Задать идентификатор запроса Context::setRequestId
description: Метод Context::setRequestId задает идентификатор запроса, в котором входит пользователь, и возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setRequestId` задает идентификатор запроса, в котором входит пользователь.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function setRequestId(?string $requestId): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| requestId\* | `string`, `null` | Идентификатор запроса. Значение `null` очищает идентификатор |

## Возвращаемое значение

Метод возвращает тот же объект `Context`.

## Особенности

Если веб-сервер передал идентификатор запроса, метод `CUser::Authorize` записывает его в контекст поверх значения из `setRequestId`.

## Примеры

**Пример.** Код задает идентификатор запроса и выводит его:

```php
<?php
use Bitrix\Main\Authentication\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = (new Context())
    ->setUserId(1)
    ->setRequestId('import-2026-001')
;

echo $context->getRequestId();
```

Код выведет:

```text
import-2026-001
```

## Смотрите также

- [Context::getRequestId](get-request-id.md)
