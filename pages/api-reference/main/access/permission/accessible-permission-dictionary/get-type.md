---
title: Получить тип права AccessiblePermissionDictionary::getType
description: Метод AccessiblePermissionDictionary::getType возвращает тип права. Словарь сам решает, какое значение вернуть для конкретного права.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessiblePermissionDictionary::getType` возвращает тип права. Тип описывает, как право показывать в форме настроек: например, переключатель или поле со значением.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\Permission\AccessiblePermissionDictionary`:

```php
public static function getType($permissionId): string;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| permissionId\* | `mixed` | Задает идентификатор права. Тип не объявлен: идентификатор права — строка или целое число, как значение константы |

## Возвращаемое значение

Метод возвращает строку — тип права. Набор типов задают константы `TYPE_TOGGLER`, `TYPE_VARIABLES`, `TYPE_MULTIVARIABLES` и `TYPE_DEPENDENT_VARIABLES` базового класса [PermissionDictionary](../permission-dictionary/index.md).

## Особенности

- Базовая реализация в классе [PermissionDictionary](../permission-dictionary/index.md) возвращает `TYPE_TOGGLER` для любого права.
- Константы `TYPE_VARIABLES`, `TYPE_MULTIVARIABLES` и `TYPE_DEPENDENT_VARIABLES` базовый класс объявляет, но сам не возвращает. Их возвращает словарь, который переопределил метод.
- Метод статический, поэтому словарь вызывают по имени класса, без создания объекта.

## Примеры

**Пример.** Словарь `DemoVariableDictionary` реализует интерфейс и возвращает тип `variables` для права `DEMO_EDIT` и `toggler` для остальных прав:

```php
<?php
use Bitrix\Main\Access\Permission\AccessiblePermissionDictionary;
use Bitrix\Main\Access\Permission\PermissionDictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoVariableDictionary implements AccessiblePermissionDictionary
{
    public const DEMO_VIEW = 1;
    public const DEMO_EDIT = 2;

    public static function getType($permissionId): string
    {
        return $permissionId === self::DEMO_EDIT
            ? PermissionDictionary::TYPE_VARIABLES
            : PermissionDictionary::TYPE_TOGGLER;
    }

    public static function getTitle($permissionId): string
    {
        return '';
    }

    public static function getList(): array
    {
        return [];
    }

    public static function getParentsPath(string $permissionId): ?string
    {
        return null;
    }
}

echo DemoVariableDictionary::getType(DemoVariableDictionary::DEMO_VIEW) . "\n";
echo DemoVariableDictionary::getType(DemoVariableDictionary::DEMO_EDIT) . "\n";
```

Код выведет:

```text
toggler
variables
```

## Смотрите также

- [AccessiblePermissionDictionary](index.md)
- [PermissionDictionary::getType](../permission-dictionary/get-type.md)
