---
title: Получить тип пользователей Spotlight::getUserType
description: Метод Spotlight::getUserType возвращает тип пользователей, для которых доступна подсказка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Spotlight::getUserType` возвращает тип пользователей, для которых доступна подсказка.

Сигнатура метода в классе `Bitrix\Main\UI\Spotlight`:

```php
public function getUserType()
```

## Возвращаемое значение

Метод возвращает значение одной из констант `Spotlight::USER_TYPE_OLD`, `Spotlight::USER_TYPE_NEW` или `Spotlight::USER_TYPE_ALL`. По умолчанию — `USER_TYPE_OLD`.

## Примеры

**Пример.** Код читает тип пользователей по умолчанию:

```php
<?php
use Bitrix\Main\UI\Spotlight;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$spotlight = new Spotlight('demo-documents-button');

echo $spotlight->getUserType();
```

Код выведет `OLD`.

## Смотрите также

- [Spotlight::setUserType](set-user-type.md)
- [Spotlight::getUserTypes](get-user-types.md)
