---
title: Получить идентификатор объекта пользовательских полей EntitySettings::getUserFieldEntityID
description: Абстрактный метод EntitySettings::getUserFieldEntityID возвращает идентификатор объекта, к которому привязаны пользовательские поля фильтра. Наследник реализует метод сам.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntitySettings::getUserFieldEntityID` возвращает идентификатор объекта, к которому привязаны пользовательские поля фильтра. По этому идентификатору фильтр находит настройки и значения пользовательских полей. Метод абстрактный, наследник обязан его реализовать.

Сигнатура метода в классе `Bitrix\Main\Filter\EntitySettings`:

```php
abstract public function getUserFieldEntityID();
```

## Возвращаемое значение

Метод возвращает строку `string` с идентификатором объекта пользовательских полей. Конкретное значение задает наследник, в базовом классе значения нет.

## Реализации

Готовые наследники возвращают такие значения:

| Класс | Модуль | Что возвращает |
| --- | --- | --- |
| `UserSettings` | `main` | Результат `UserTable::getUfId()`, строка `'USER'` |
| `WorkgroupSettings` | `socialnetwork` | Идентификатор пользовательских полей рабочей группы из `WorkgroupTable` |
| `UserToGroupSettings` | `socialnetwork` | Идентификатор пользовательских полей связи пользователя и группы |
| `EntitySettings` (абстрактный) | `crm` | Идентификатор пользовательских полей конкретного объекта CRM, например сделки |

## Особенности

В модуле `main` метод `UserTable::getUfId` возвращает строку `'USER'`. Поэтому настройки фильтра пользователей и пользовательские поля пользователя используют один идентификатор.

## Примеры

**Пример.** Код создает настройки пользователей из модуля `main` и выводит тип объекта и идентификатор пользовательских полей:

```php
<?php
use Bitrix\Main\Filter\UserSettings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = new UserSettings(['ID' => 'cowork_user_filter']);

echo $settings->getEntityTypeName(), ' ', $settings->getUserFieldEntityID();
```

Код выведет `USER USER`.

## Смотрите также

- [EntitySettings](index.md)
- [getEntityTypeName](get-entity-type-name.md)
