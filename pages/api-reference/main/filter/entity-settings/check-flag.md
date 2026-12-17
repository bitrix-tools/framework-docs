---
title: Проверить флаг EntitySettings::checkFlag
description: Метод EntitySettings::checkFlag проверяет, что в наборе флагов настроек включены все биты указанного флага.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntitySettings::checkFlag` проверяет, что в наборе флагов настроек включены все биты указанного флага. Набор хранится в защищенном свойстве `flags` и задается ключом `flags` конструктора.

Сигнатура метода в классе `Bitrix\Main\Filter\EntitySettings`:

```php
public function checkFlag($flag)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| flag\* | `int` | Задает флаг или набор флагов в виде битовой маски. Тип описан в докблоке, сигнатура тип не объявляет |

## Возвращаемое значение

Метод возвращает `bool`. Значение `true` означает, что все биты флага `flag` включены в набор настроек. Значение `false` означает, что хотя бы одного бита в наборе нет.

## Особенности

Метод сравнивает результат побитового И с самим флагом. Поэтому `checkFlag(0)` всегда возвращает `true`, а флаг из нескольких битов дает `true` только при всех установленных битах.

Набор флагов хранится как целое число. Конструктор приводит значение ключа `flags` к `int`, поэтому проверка работает с числовой маской.

## Примеры

**Пример.** Наследник объявляет два флага. Код создает настройки с обоими флагами и проверяет ноль, отдельные флаги и набор с недостающим битом:

```php
<?php
use Bitrix\Main\Filter\EntitySettings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class CoworkFlagSettings extends EntitySettings
{
    const FLAG_COLOR = 1;
    const FLAG_SIZE = 2;

    public function getEntityTypeName()
    {
        return 'COWORK_FLAG';
    }

    public function getUserFieldEntityID()
    {
        return 'COWORK_FLAG';
    }
}

$settings = new CoworkFlagSettings([
    'ID' => 'cowork_demo',
    'flags' => CoworkFlagSettings::FLAG_COLOR | CoworkFlagSettings::FLAG_SIZE,
]);

var_export([
    'zero' => $settings->checkFlag(0),
    'color' => $settings->checkFlag(CoworkFlagSettings::FLAG_COLOR),
    'all' => $settings->checkFlag(CoworkFlagSettings::FLAG_COLOR | CoworkFlagSettings::FLAG_SIZE),
    'missing' => $settings->checkFlag(CoworkFlagSettings::FLAG_COLOR | 4),
]);
```

Код выведет:

```text
array (
  'zero' => true,
  'color' => true,
  'all' => true,
  'missing' => false,
)
```

Значение `zero` равно `true`, потому что `checkFlag(0)` всегда проходит проверку. Значение `missing` равно `false`, потому что бита `4` в наборе нет.

## Смотрите также

- [EntitySettings](index.md)
- [getEntityTypeName](get-entity-type-name.md)
