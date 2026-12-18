---
title: Проверить фильтр на доступ UserFieldAccess::canReadWithFilter
description: Метод UserFieldAccess::canReadWithFilter сообщает, можно ли применить фильтр к списку пользовательских полей с учетом прав пользователя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldAccess::canReadWithFilter` проверяет, что фильтр можно применить к списку полей. Контроллер `Bitrix\Main\Controller\UserFieldConfig` вызывает его перед запросом списка полей.

Сигнатура метода в классе `Bitrix\Main\UserField\UserFieldAccess`:

```php
public function canReadWithFilter(array $filter): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter\* | `array` | Фильтр ORM для таблицы пользовательских полей |

## Возвращаемое значение

`true`, если [prepareFilter](prepare-filter.md) вернул массив. `false`, если фильтр после подготовки пуст и метод вернул `null`.

## Особенности

Метод не выполняет запрос к базе данных. Он проверяет только результат подготовки фильтра.

Разрешение на чтение списка не заменяет проверку отдельного поля. Для одного поля используйте [canRead](can-read.md).

## Примеры

**Пример.** Код проверяет фильтр с доступным кодом объекта и с чужим кодом:

```php
<?php
use Bitrix\Main\UserField\UserFieldAccess;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class UserFieldAccessDemo extends UserFieldAccess
{
    protected function getAvailableEntityIds(): array
    {
        return ['USER', 'CRM_DEAL'];
    }
}

$access = new UserFieldAccessDemo(1);

var_export($access->canReadWithFilter(['ENTITY_ID' => 'CRM_DEAL']));
echo PHP_EOL;
var_export($access->canReadWithFilter(['ENTITY_ID' => 'IBLOCK_1']));
```

Код выведет:

```text
true
false
```

## Смотрите также

- [prepareFilter](prepare-filter.md)
- [canRead](can-read.md)
