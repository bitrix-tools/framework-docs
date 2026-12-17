---
title: Проверить доступность поля экстранет-пользователей UserDataProvider::getExtranetAvailability
description: Статический метод UserDataProvider::getExtranetAvailability проверяет установку модуля extranet, настройку экстранет-сайта и доступность экстранет-пользователей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserDataProvider::getExtranetAvailability` определяет, нужно ли выводить в фильтре поле экстранет-пользователей. Условие выполняется, когда верны все проверки:

- модуль `extranet` установлен;
- опция `extranet` `extranet_site` не пуста, то есть экстранет-сайт настроен;
- настройки портала модуля `extranet` сообщают, что экстранет-пользователи доступны.

Последняя проверка появилась позже остальных, поэтому метод сначала сверяет, есть ли нужный метод у настроек портала, и на старых сборках модуля вызов не выполняет.

Сигнатура метода в классе `Bitrix\Main\Filter\UserDataProvider`:

```php
public static function getExtranetAvailability(): bool
```

## Возвращаемое значение

`bool` — `true`, если поле экстранет-пользователей показывается, иначе `false`.

## Особенности

- Результат кешируется в статической переменной на время хита.
- На портале без модуля `extranet` метод возвращает `false` и остальные проверки не выполняет.

## Примеры

**Пример.** Код выводит результат проверки на текущем портале:

```php
<?php
use Bitrix\Main\Filter\UserDataProvider;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_export(UserDataProvider::getExtranetAvailability());
```

На портале без модуля `extranet` код выведет:

```text
false
```

## Смотрите также

- [UserDataProvider](index.md)
- [extranetSite](extranet-site.md)
