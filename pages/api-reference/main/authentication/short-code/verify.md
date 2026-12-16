---
title: Проверить код ShortCode::verify
description: Метод ShortCode::verify проверяет код, который ввел пользователь, считает попытки ввода и возвращает Bitrix\Main\Result.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ShortCode::verify` проверяет код, который ввел пользователь. Метод не авторизует пользователя. Если проверка прошла, авторизуйте пользователя сами и укажите способ входа `Method::EmailCode`.

Сигнатура метода в классе `Bitrix\Main\Authentication\ShortCode`:

```php
public function verify($code)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Код, который ввел пользователь |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Result](../../result/index.md). Если код верный, результат успешный. Иначе в результате одна ошибка из таблицы.

| Код ошибки | Когда возникает |
| --- | --- |
| `ERR_CONFIRM_CODE` | Код неверный, устарел или содержит не только цифры |
| `ERR_RETRY_COUNT` | Код вводили больше трех раз. Метод не проверяет код, даже верный |

## Особенности

После трех неверных кодов следующий вызов вернет `ERR_RETRY_COUNT`. Попытки снова доступны, когда новый код отправляют позже, чем через 600 секунд после первой отправки, и вызывают [saveDateSent](save-date-sent.md).

После успешной проверки код остается действительным до конца своего срока.

## Примеры

**Пример.** Код проверяет код, который ввел пользователь с идентификатором `1`, и авторизует пользователя:

```php
<?php
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\Authentication\Method;
use Bitrix\Main\Authentication\ShortCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$userId = 1;
$code = '000000';

$context = (new Context())->setUserId($userId);
$result = (new ShortCode($context))->verify($code);

if ($result->isSuccess())
{
    $context->setMethod(Method::EmailCode);
    $USER->Authorize($context);

    echo 'Logged in';
}
else
{
    echo implode(', ', array_map(fn($error) => $error->getCode(), $result->getErrors()));
}
```

Для неверного кода пример выведет:

```text
ERR_CONFIRM_CODE
```

## Смотрите также

- [ShortCode::generate](generate.md)
- [Context::setMethod](../context/set-method.md)
