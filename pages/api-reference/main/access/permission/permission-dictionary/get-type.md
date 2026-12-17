---
title: Получить тип права PermissionDictionary::getType
description: Статический метод PermissionDictionary::getType возвращает тип права. В базовом классе это всегда toggler, наследники переопределяют метод и возвращают собственный тип.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `PermissionDictionary::getType` возвращает тип права. Подсистема прав использует тип, чтобы выбрать вид поля для права в форме настроек.

Сигнатура метода в классе `Bitrix\Main\Access\Permission\PermissionDictionary`:

```php
public static function getType($permissionId): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| permissionId\* | `mixed` | Задает идентификатор права. Тип не объявлен: идентификатор права — строка или целое число, как значение константы. В базовой реализации метод параметр не использует |

## Возвращаемое значение

Метод возвращает строку — тип права. Базовая реализация возвращает константу `TYPE_TOGGLER` со значением `toggler` для любого права.

## Особенности

- Параметр `permissionId` в базовой реализации не используется. Метод возвращает один и тот же тип для всех прав словаря. В докблоке метода стоит пометка, что тип может быть не только `toggler`.
- Константы `TYPE_VARIABLES`, `TYPE_MULTIVARIABLES` и `TYPE_DEPENDENT_VARIABLES` базовый класс объявляет, но в `getType` не применяет. Их используют наследники, которые переопределяют метод.
- Метод [getPermission](get-permission.md) не вызывает `getType`. Поле `type` в описании права фиксировано и равно `TYPE_TOGGLER`, поэтому переопределенный `getType` на форму настроек прав не влияет.
- Словарь модуля `sign` переопределяет метод: возвращает `TYPE_VARIABLES` для права из словаря и пустую строку, если права в словаре нет.

## Примеры

**Пример.** В примере объявлен словарь `DemoPermissionDictionary` и его наследник `DemoVariableDictionary`, который переопределяет метод и возвращает `TYPE_VARIABLES`. Код вызывает метод у обоих классов:

```php
<?php
use Bitrix\Main\Access\Permission\PermissionDictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoPermissionDictionary extends PermissionDictionary
{
    public const DEMO_VIEW = 1;
}

// наследник, который описывает права с несколькими значениями
class DemoVariableDictionary extends DemoPermissionDictionary
{
    public static function getType($permissionId): string
    {
        return static::TYPE_VARIABLES;
    }
}

echo DemoPermissionDictionary::getType(DemoPermissionDictionary::DEMO_VIEW) . "\n";
echo DemoVariableDictionary::getType(DemoVariableDictionary::DEMO_VIEW) . "\n";
```

Код выведет:

```text
toggler
variables
```

## Смотрите также

- [PermissionDictionary](index.md)
- [PermissionDictionary::getPermission](get-permission.md)
