---
title: Проверить доступность поля уволенных UserDataProvider::getFiredAvailability
description: Статический метод UserDataProvider::getFiredAvailability проверяет настройку показа уволенных сотрудников, права пользователя и экстранет-сайт.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserDataProvider::getFiredAvailability` определяет, нужно ли выводить в фильтре поле уволенных сотрудников. Условие выполняется, если верно хотя бы одно из двух:

- опция `bitrix24` `show_fired_employees` не равна `N`, по умолчанию она равна `Y`;
- текущий пользователь может выполнять операцию `edit_all_users`.

Дополнительно метод требует, чтобы запрос обрабатывался не на экстранет-сайте: результат [extranetSite](extranet-site.md) должен быть `false`.

Сигнатура метода в классе `Bitrix\Main\Filter\UserDataProvider`:

```php
public static function getFiredAvailability(): bool
```

## Возвращаемое значение

`bool` — `true`, если поле уволенных показывается, иначе `false`.

## Особенности

- Результат кешируется в статической переменной на время хита.
- Для гостя на портале, где показ уволенных выключен, метод вернет `false`.

## Примеры

**Пример.** Код выводит результат проверки на текущем портале:

```php
<?php
use Bitrix\Main\Filter\UserDataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_export(UserDataProvider::getFiredAvailability());
```

На портале с настройкой по умолчанию код выведет:

```text
true
```

## Смотрите также

- [UserDataProvider](index.md)
- [extranetSite](extranet-site.md)
