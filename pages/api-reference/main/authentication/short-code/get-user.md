---
title: Получить пользователя кода ShortCode::getUser
description: Метод ShortCode::getUser возвращает ORM-объект пользователя, для которого создан код.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ShortCode::getUser` возвращает пользователя, для которого создан код. Метод загружает пользователя из базы данных.

Сигнатура метода в классе `Bitrix\Main\Authentication\ShortCode`:

```php
public function getUser()
```

## Возвращаемое значение

Метод возвращает ORM-объект пользователя `Bitrix\Main\EO_User` класса [UserTable](../../user-table/index.md).

## Примеры

**Пример.** Код проверяет код и выводит идентификатор пользователя, если код верный:

```php
<?php
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\Authentication\ShortCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = (new Context())->setUserId(1);
$shortCode = new ShortCode($context);

if ($shortCode->verify('000000')->isSuccess())
{
    echo 'Code is valid for user ' . $shortCode->getUser()->getId();
}
```

## Смотрите также

- [ShortCode::verify](verify.md)
- [UserTable](../../user-table/index.md)
