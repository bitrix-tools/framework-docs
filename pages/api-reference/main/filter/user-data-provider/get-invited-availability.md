---
title: Проверить доступность поля приглашенных UserDataProvider::getInvitedAvailability
description: Статический метод UserDataProvider::getInvitedAvailability требует авторизованного пользователя и скрывает поле на настроенном экстранет-сайте.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserDataProvider::getInvitedAvailability` определяет, нужно ли выводить в фильтре поле приглашенных сотрудников. Пользователь должен быть авторизован. Кроме того, должно выполняться хотя бы одно из условий:

- модуль `extranet` не установлен;
- опция `extranet` `extranet_site` пуста, то есть мастер установки экстранета еще не запускали;
- текущий сайт не экстранет-сайт: результат [extranetSite](extranet-site.md) равен `false`.

Сигнатура метода в классе `Bitrix\Main\Filter\UserDataProvider`:

```php
public static function getInvitedAvailability()
```

## Возвращаемое значение

`bool` — `true`, если поле приглашенных показывается, иначе `false`.

## Особенности

- Результат кешируется в статической переменной на время хита.
- Под авторизованным сотрудником на обычном сайте метод вернет `true`, для неавторизованного посетителя — `false`.

## Примеры

**Пример.** Код выводит результат проверки на текущем портале:

```php
<?php
use Bitrix\Main\Filter\UserDataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_export(UserDataProvider::getInvitedAvailability());
```

Для неавторизованного посетителя код выведет:

```text
false
```

## Смотрите также

- [UserDataProvider](index.md)
- [extranetSite](extranet-site.md)
