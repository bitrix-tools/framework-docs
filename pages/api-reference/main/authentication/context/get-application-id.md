---
title: Получить идентификатор приложения Context::getApplicationId
description: Метод Context::getApplicationId возвращает идентификатор приложения, по паролю которого вошел пользователь, или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getApplicationId` возвращает идентификатор приложения, по паролю которого вошел пользователь. Это ключ `ID` из списка [ApplicationManager::getApplications](../application-manager/get-applications.md).

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function getApplicationId(): ?string
```

## Возвращаемое значение

Метод возвращает идентификатор приложения `string`. Если пользователь вошел не по паролю приложения, метод возвращает `null`.

## Особенности

Если метод вернул не `null`, ядро на каждом хите проверяет адрес запроса методом [ApplicationManager::checkScope](../application-manager/check-scope.md). Что происходит с запросом вне адресов приложения, описано на странице этого метода.

## Примеры

**Пример.** Код выводит приложение, по паролю которого вошел текущий пользователь:

```php
<?php
require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$applicationId = $USER->getContext()->getApplicationId();

echo $applicationId ?? 'Not an application password';
```

## Смотрите также

- [Context::setApplicationId](set-application-id.md)
- [Context::getApplicationPasswordId](get-application-password-id.md)
- [ApplicationManager::checkScope](../application-manager/check-scope.md)
