---
title: Проверить доступность поля интеграторов UserDataProvider::getIntegratorAvailability
description: Статический метод UserDataProvider::getIntegratorAvailability требует права edit_all_users и установленный модуль bitrix24.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserDataProvider::getIntegratorAvailability` определяет, нужно ли выводить в фильтре поле интеграторов. Условие выполняется, когда верно все перечисленное:

- текущий пользователь может выполнять операцию `edit_all_users`;
- модуль `bitrix24` установлен;
- модуль `extranet` не установлен, либо экстранет-сайт настроен и запрос обрабатывается не на нем.

Сигнатура метода в классе `Bitrix\Main\Filter\UserDataProvider`:

```php
public static function getIntegratorAvailability()
```

## Возвращаемое значение

`bool` — `true`, если поле интеграторов показывается, иначе `false`.

## Особенности

- Результат кешируется в статической переменной на время хита.
- Для пользователя без права `edit_all_users` метод возвращает `false` и остальные проверки не выполняет.

## Примеры

**Пример.** Код выводит результат проверки на текущем портале:

```php
<?php
use Bitrix\Main\Filter\UserDataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_export(UserDataProvider::getIntegratorAvailability());
```

Для пользователя без права `edit_all_users` код выведет:

```text
false
```

## Смотрите также

- [UserDataProvider](index.md)
- [extranetSite](extranet-site.md)
