---
title: Получить настройки нового поля UserFieldAccess::getDefaultSettings
description: Метод UserFieldAccess::getDefaultSettings возвращает значения настроек, которые подставляют новому пользовательскому полю.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldAccess::getDefaultSettings` возвращает настройки, которые подставляют новому пользовательскому полю. Базовая реализация возвращает пустой массив, поэтому значения задает форма настройки поля.

Сигнатура метода в классе `Bitrix\Main\UserField\UserFieldAccess`:

```php
public function getDefaultSettings(array $field): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| field\* | `array` | Описание поля с ключами `ENTITY_ID` и `USER_TYPE_ID` |

## Возвращаемое значение

Массив значений настроек. Базовая реализация возвращает `[]`.

## Особенности

Наследник может вернуть значения для отдельных типов полей. В модуле `crm` метод возвращает точность `PRECISION` со значением `2` для поля типа `double`, если код объекта принадлежит CRM.

## Примеры

**Пример.** Код выводит настройки базовой реализации:

```php
<?php
use Bitrix\Main\UserField\UserFieldAccess;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class UserFieldAccessDemo extends UserFieldAccess
{
    protected function getAvailableEntityIds(): array
    {
        return ['USER'];
    }
}

var_export((new UserFieldAccessDemo(1))->getDefaultSettings([
    'ENTITY_ID' => 'USER',
    'USER_TYPE_ID' => 'string',
]));
```

Код выведет:

```text
array (
)
```

## Смотрите также

- [canAdd](can-add.md)
- [getRestrictedTypesForEntity](get-restricted-types-for-entity.md)
