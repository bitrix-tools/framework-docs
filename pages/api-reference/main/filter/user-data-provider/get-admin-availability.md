---
title: Проверить доступность поля администраторов UserDataProvider::getAdminAvailability
description: Статический метод UserDataProvider::getAdminAvailability скрывает поле администраторов только на настроенном экстранет-сайте.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserDataProvider::getAdminAvailability` определяет, нужно ли выводить в фильтре поле администраторов. В отличие от остальных проверок, права пользователя он не смотрит: условие выполняется, если верно хотя бы одно из перечисленного:

- модуль `extranet` не установлен;
- опция `extranet` `extranet_site` пуста;
- запрос обрабатывается не на экстранет-сайте.

Сигнатура метода в классе `Bitrix\Main\Filter\UserDataProvider`:

```php
public static function getAdminAvailability()
```

## Возвращаемое значение

`bool` — `true`, если поле администраторов показывается, иначе `false`.

## Особенности

- Результат кешируется в статической переменной на время хита, поэтому повторные вызовы условия не пересчитывают.
- На обычном портале без экстранет-сайта метод возвращает `true`: оба первых условия выполняются.

## Примеры

**Пример.** Код выводит результат проверки на текущем портале:

```php
<?php
use Bitrix\Main\Filter\UserDataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_export(UserDataProvider::getAdminAvailability());
```

На обычном портале без экстранет-сайта код выведет:

```text
true
```

## Смотрите также

- [UserDataProvider](index.md)
- [extranetSite](extranet-site.md)
