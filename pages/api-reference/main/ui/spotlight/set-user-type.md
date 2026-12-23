---
title: Задать тип пользователей Spotlight::setUserType
description: 'Метод Spotlight::setUserType задает, каким пользователям доступна подсказка: давним, новым или всем.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::setUserType` задает, каким пользователям доступна подсказка. Чем новые пользователи отличаются от давних, задает метод [setUserTimeSpan](set-user-time-span.md).

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function setUserType($userType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userType\* | `string` | Тип пользователей — константа класса `Spotlight` из раздела [Типы пользователей](index.md#user-types) |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если передать строку не из констант, метод не меняет тип и не сообщает об ошибке.
- Объект не сохраняет тип между запросами. Задавайте его перед каждой проверкой.

## Примеры

**Пример.** Код открывает подсказку всем пользователям и пробует передать неизвестный тип:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');
$spotlight->setUserType(Spotlight::USER_TYPE_ALL);
$spotlight->setUserType('UNKNOWN');

echo $spotlight->getUserType();
```

Код выведет `ALL`. Неизвестный тип метод не сохранил.

## Смотрите также

- [Spotlight::getUserType](get-user-type.md)
- [Spotlight::getUserTypes](get-user-types.md)
- [Spotlight::setUserTimeSpan](set-user-time-span.md)
