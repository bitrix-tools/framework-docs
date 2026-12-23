---
title: Получить значение атрибута Attributes::get
description: Метод Attributes::get возвращает значение атрибута по имени или null, если атрибута нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Attributes::get` возвращает значение атрибута по имени. Значение приходит в том виде, в котором его записали: строка, число, массив или объект.

Сигнатура метода в классе `Bitrix\Main\Html\Attributes`:

```php
public function get(string $name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя атрибута в наборе, например `class` или `data-entity` |

## Возвращаемое значение

Метод возвращает сохраненное значение атрибута. Если атрибута нет или его значение равно `null`, метод возвращает `null`.

Тип возвращаемого значения в сигнатуре не объявлен, поэтому ограничений на тип значения нет.

## Особенности

Метод только читает набор. Строку разметки он не собирает, для этого объект приводят к строке.

## Примеры

**Пример.** Код читает заданный атрибут и атрибут, которого нет в наборе:

```php
<?php
use Bitrix\Main\Html\Attributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = (new Attributes())->set('class', 'demo-cell');

var_dump($attributes->get('class'));
var_dump($attributes->get('style'));
```

Код выведет:

```text
string(9) "demo-cell"
NULL
```

## Смотрите также

- [Attributes::set](set.md)
- [Attributes::remove](remove.md)
