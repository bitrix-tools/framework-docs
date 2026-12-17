---
title: Проверить доступность поля посетителей UserDataProvider::getVisitorAvailability
description: Статический метод UserDataProvider::getVisitorAvailability требует у текущего пользователя право edit_all_users.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserDataProvider::getVisitorAvailability` определяет, нужно ли выводить в фильтре поле посетителей. Единственное условие — текущий пользователь может выполнять операцию `edit_all_users`.

Сигнатура метода в классе `Bitrix\Main\Filter\UserDataProvider`:

```php
public static function getVisitorAvailability(): bool
```

## Возвращаемое значение

`bool` — `true`, если поле посетителей показывается, иначе `false`.

## Особенности

- Результат кешируется в статической переменной на время хита.
- Для пользователя без права `edit_all_users` метод возвращает `false`.

## Примеры

**Пример.** Код выводит результат проверки на текущем портале:

```php
<?php
use Bitrix\Main\Filter\UserDataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_export(UserDataProvider::getVisitorAvailability());
```

Для пользователя без права `edit_all_users` код выведет:

```text
false
```

## Смотрите также

- [UserDataProvider](index.md)
