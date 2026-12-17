---
title: Проверить экстранет-сайт UserDataProvider::extranetSite
description: Статический метод UserDataProvider::extranetSite проверяет модуль extranet и текущий сайт, результат кешируется на время хита.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserDataProvider::extranetSite` проверяет два условия: модуль `extranet` установлен и текущий сайт — экстранет-сайт. Если оба условия выполнены, метод возвращает `true`.

Сигнатура метода в классе `Bitrix\Main\Filter\UserDataProvider`:

```php
public static function extranetSite()
```

## Возвращаемое значение

`bool` — `true`, если запрос обрабатывается на экстранет-сайте, иначе `false`.

## Особенности

- Результат записывается в статическую переменную и повторно не вычисляется: на протяжении одного хита метод отвечает одинаково.
- Метод используют статические проверки видимости полей: [getFiredAvailability](get-fired-availability.md), [getInvitedAvailability](get-invited-availability.md), [getIntegratorAvailability](get-integrator-availability.md) и [getAdminAvailability](get-admin-availability.md). На экстранет-сайте эти поля скрываются.

## Примеры

**Пример.** Код выводит результат проверки на текущем портале:

```php
<?php
use Bitrix\Main\Filter\UserDataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_export(UserDataProvider::extranetSite());
```

На портале без экстранет-сайта код выведет:

```text
false
```

## Смотрите также

- [UserDataProvider](index.md)
