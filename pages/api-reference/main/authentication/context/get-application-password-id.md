---
title: Получить идентификатор пароля приложения Context::getApplicationPasswordId
description: Метод Context::getApplicationPasswordId возвращает идентификатор пароля приложения, по которому вошел пользователь, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getApplicationPasswordId` возвращает идентификатор пароля приложения, по которому вошел пользователь. Это поле `ID` записи [ApplicationPasswordTable](../application-password-table/index.md).

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function getApplicationPasswordId(): ?int
```

## Возвращаемое значение

Метод возвращает идентификатор пароля `int`. Если пользователь вошел не по паролю приложения, метод возвращает `null`.

## Особенности

При входе по паролю приложения метод `CUser::Authorize` записывает в поля `DATE_LOGIN` и `LAST_IP` пароля с этим идентификатором дату и IP-адрес входа.

## Примеры

**Пример.** Код выводит комментарий к паролю приложения, по которому вошел текущий пользователь:

```php
<?php
use Bitrix\Main\Authentication\ApplicationPasswordTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$passwordId = $USER->getContext()->getApplicationPasswordId();

if ($passwordId !== null)
{
    $row = ApplicationPasswordTable::getRowById($passwordId);

    echo $row['COMMENT'] ?? '';
}
```

## Смотрите также

- [Context::setApplicationPasswordId](set-application-password-id.md)
- [Context::getApplicationId](get-application-id.md)
