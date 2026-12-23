---
title: Получить маску типа поля Field::getTypeMask
description: Абстрактный метод Field::getTypeMask возвращает битовую маску типа поля из класса FieldTypeMask. Наследник обязан реализовать метод.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::getTypeMask` возвращает битовую маску типа поля. Маску задает наследник, сам класс `Field` метод не реализует.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
abstract public function getTypeMask();
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает целое число с константой класса `FieldTypeMask`:

| Значение | Константа | Какое поле описывает |
| --- | --- | --- |
| `1` | Константа `SCALAR` | Поле с колонкой в таблице |
| `2` | Константа `EXPRESSION` | Вычисляемое выражение |
| `4` | Константа `USERTYPE` | Поле пользовательского типа |
| `8` | Константа `REFERENCE` | Связь с одной записью |
| `16` | Константа `ONE_TO_MANY` | Связь с набором записей |
| `32` | Константа `MANY_TO_MANY` | Связь многие ко многим |

## Особенности

- Класс `FieldTypeMask` содержит составные маски `FLAT`, `RELATION` и `ALL`. Маску поля с ними сравнивают через побитовое И.
- Маску использует объект ORM. Метод `EntityObject::collectValues` по маске отбрасывает значения полей, которые в нее не входят.
- Скалярное поле возвращает `SCALAR`. Связь вида один ко многим возвращает `ONE_TO_MANY`.

## Примеры

**Пример.** Код сравнивает маски двух полей таблицы пользователей с константами:

```php
<?php
use Bitrix\Main\ORM\Fields\FieldTypeMask;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$scalarMask = UserTable::getEntity()->getField('LOGIN')->getTypeMask();
$relationMask = UserTable::getEntity()->getField('GROUPS')->getTypeMask();

$maskClass = FieldTypeMask::class;

var_dump($scalarMask === constant($maskClass . '::SCALAR'));
var_dump($relationMask === constant($maskClass . '::ONE_TO_MANY'));
var_dump($scalarMask, $relationMask);
```

Код выведет:

```text
bool(true)
bool(true)
int(1)
int(16)
```

## Смотрите также

- [ScalarField](../scalar-field/index.md)
- [ArrayField](../array-field/index.md)
