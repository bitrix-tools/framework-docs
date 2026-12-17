---
title: Создать провайдер полей списка сотрудников UserDataProvider::__construct
description: Конструктор UserDataProvider принимает настройки UserSettings и сохраняет их в защищенном свойстве settings.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `UserDataProvider::__construct` принимает настройки списка сотрудников и сохраняет их в защищенном свойстве `settings`. Других проверок и обращений к базе нет.

Сигнатура метода в классе `Bitrix\Main\Filter\UserDataProvider`:

```php
public function __construct(UserSettings $settings)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| settings\* | `UserSettings` | Задает настройки списка: идентификатор, белый список полей и другие параметры `main.ui.filter` |

Тип параметра строгий: передать базовый [Settings](../settings/index.md) или [EntitySettings](../entity-settings/index.md) нельзя.

## Что получается в результате

Провайдер с сохраненными настройками. Их возвращает [getSettings](../data-provider/get-settings.md), из них же `prepareFields` берет белый список.

## Примеры

**Пример.** Код создает провайдер с белым списком из двух полей и выводит идентификатор настроек:

```php
<?php
use Bitrix\Main\Filter\UserDataProvider;
use Bitrix\Main\Filter\UserSettings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = new UserSettings([
    'ID' => 'user_filter',
    'WHITE_LIST' => ['NAME', 'LOGIN'],
]);
$provider = new UserDataProvider($settings);

echo $provider->getSettings()->getID();
```

Код выведет:

```text
user_filter
```

## Смотрите также

- [UserDataProvider](index.md)
- `Bitrix\Main\Filter\UserSettings` — настройки списка сотрудников
