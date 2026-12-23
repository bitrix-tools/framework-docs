---
title: Удалить атрибут Attributes::remove
description: Метод Attributes::remove удаляет атрибут по имени и возвращает значение, которое было записано.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Attributes::remove` удаляет атрибут из набора и возвращает его значение. Так компонент `main.ui.grid` забирает атрибут `class` у набора атрибутов ячейки заголовка и выводит значение в собственном атрибуте `class` элемента `th`.

Сигнатура метода в классе `Bitrix\Main\Html\Attributes`:

```php
public function remove(string $name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя атрибута, который нужно убрать из набора |

## Возвращаемое значение

Метод возвращает значение удаленного атрибута. Если такого атрибута не было, метод возвращает `null`.

## Особенности

- Метод убирает атрибут из набора безусловно. Вызов `unset` стоит в блоке `finally`, а не после возврата значения.
- Атрибут со значением `null` метод тоже удаляет, а возвращает `null`.
- После вызова метод [get](get.md) возвращает для этого имени `null`.

## Примеры

**Пример.** Код убирает атрибут `class`, читает его повторно и выводит оставшиеся атрибуты:

```php
<?php
use Bitrix\Main\Html\Attributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = (new Attributes())
    ->set('class', 'demo-cell')
    ->set('id', 'demo-price');

var_dump($attributes->remove('class'));
var_dump($attributes->get('class'));
var_dump((string)$attributes);
```

Код выведет:

```text
string(9) "demo-cell"
NULL
string(17) " id="demo-price" "
```

## Смотрите также

- [Attributes::get](get.md)
- [Layout::getCellAttributes](../../grid/column/ui/layout/get-cell-attributes.md)
