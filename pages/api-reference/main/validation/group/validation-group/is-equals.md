---
title: Сравнить группы ValidationGroup::isEquals
description: Метод ValidationGroup::isEquals сравнивает две группы проверки. Строки, элементы перечисления со значением и объекты Stringable совпадают, если совпадают их строковые значения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ValidationGroup::isEquals` сравнивает группу с другой группой. По результату метода сервис [ValidationService](../../validation-service/index.md) решает, применять ли атрибут.

Сигнатура метода в классе `Bitrix\Main\Validation\Group\ValidationGroup`:

```php
public function isEquals(self $other): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| other\* | `ValidationGroup` | Задает группу для сравнения |

## Возвращаемое значение

Метод возвращает `true`, если группы совпадают, иначе — `false`.

## Особенности

Метод сравнивает значения групп в два шага:

1. Если значения строго равны (`===`), группы совпадают. Так совпадают две пустые группы, одинаковые строки, один и тот же элемент перечисления или один и тот же объект.
2. Иначе метод приводит значения к строкам и сравнивает строки строго. Строка остается строкой, у элемента перечисления со значением (`BackedEnum`) метод берет значение, а у объекта `Stringable` — результат `__toString`.

Метод не приводит к строке пустую группу и элемент перечисления без значения. Такие группы совпадают только сами с собой.

| Группа | Другая группа | Результат |
| --- | --- | --- |
| `'update'` | `'update'` | `true` |
| `'update'` | элемент `DemoBackedGroup::Update` со значением `'update'` | `true` |
| `'1'` | элемент перечисления со значением `1` | `true` |
| `null` | `null` | `true` |
| `null` | `''` | `false` |
| элемент `DemoPureGroup::Update` без значения | тот же элемент | `true` |
| элемент `DemoPureGroup::Update` без значения | `'Update'` | `false` |

## Примеры

**Пример.** Код сравнивает группу из строки с элементами двух перечислений — со значением и без значения:

```php
<?php
use Bitrix\Main\Validation\Group\ValidationGroup;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

enum DemoBackedGroup: string
{
    case Update = 'update';
}

enum DemoPureGroup
{
    case Update;
}

$group = ValidationGroup::create('update');

var_dump($group->isEquals(ValidationGroup::create(DemoBackedGroup::Update)));
var_dump($group->isEquals(ValidationGroup::create(DemoPureGroup::Update)));
var_dump(
    ValidationGroup::create(DemoPureGroup::Update)
        ->isEquals(ValidationGroup::create(DemoPureGroup::Update))
);
```

Код выведет:

```text
bool(true)
bool(false)
bool(true)
```

Элемент `DemoPureGroup::Update` без значения не совпадает со строкой, даже если имя элемента совпадает с ней.

## Смотрите также

- [ValidationGroup::create](create.md)
- [ValidationGroup::isNull](is-null.md)
- [ValidationService::validate](../../validation-service/validate.md)
