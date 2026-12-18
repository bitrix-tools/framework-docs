---
title: Задать, показывать ли колонку по умолчанию Column::setDefault
description: Метод Grid\Column\Column::setDefault задает, показывать ли колонку грида, пока пользователь не настроил набор колонок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::setDefault` задает, показывать ли колонку по умолчанию. Колонку по умолчанию грид показывает, пока пользователь не выбрал колонки в настройках грида.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function setDefault(bool $default): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| default\* | `bool` | Задает показ колонки по умолчанию. Значение `true` показывает колонку |

## Возвращаемое значение

Метод возвращает тот же объект `Column`, поэтому вызовы можно объединить в цепочку.

## Особенности

- У новой колонки значение `false`. Если не отметить ни одну колонку, грид без настроек пользователя не показывает колонок.
- Метод [Grid::getVisibleColumnsIds](../../grid/get-visible-columns-ids.md) возвращает колонки по умолчанию, если пользователь еще не настроил грид.

## Примеры

**Пример.** Код отмечает колонку как показанную по умолчанию:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('TITLE');

var_dump($column->isDefault());

$column->setDefault(true);

var_dump($column->isDefault());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [Column::isDefault](is-default.md)
- [Grid::getVisibleColumnsIds](../../grid/get-visible-columns-ids.md)
