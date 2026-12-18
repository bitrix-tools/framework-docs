---
title: Задать настройку редактирования Column::setEditable
description: Метод Grid\Column\Column::setEditable разрешает или запрещает редактировать значения колонки грида и задает поле ввода — по типу колонки или объектом Editable\Config.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::setEditable` разрешает или запрещает редактировать значения колонки в гриде. Метод принимает `true`, `false` или готовую настройку поля ввода — объект [Editable\Config](../editable/config/index.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function setEditable($value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `bool`, `Bitrix\Main\Grid\Column\Editable\Config` | Задает настройку редактирования. Значение `true` создает настройку по типу колонки, `false` убирает настройку |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

Со значением `true` метод создает объект `Editable\Config`. Имя поля — идентификатор колонки, тип поля ввода — по типу колонки:

| Тип колонки | Тип поля ввода |
| --- | --- |
| `text`, `input` | `TEXT` |
| `int`, `double`, `number` | `NUMBER` |
| `checkbox` | `CHECKBOX` |
| `date`, `calendar` | `DATE` |
| `list`, `select` | `DROPDOWN` |
| `multiselect` | `MULTISELECT` |
| `money` | `MONEY` |
| `file` | `IMAGE` |
| `html` | `CUSTOM` |
| другой тип, например `tags` | `TEXT` |

Типы полей ввода — константы класса `Bitrix\Main\Grid\Editor\Types`.

## Возвращаемое значение

Метод возвращает тот же объект `Column`, поэтому вызовы можно объединить в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Аргумент `value` не `bool` и не объект `Editable\Config`, например массив или строка `'Y'` |

## Особенности

- Со значением `true` метод создает только базовый объект `Editable\Config`, без вариантов списка и списка валют. Для выпадающего списка передайте готовую настройку — объект `Bitrix\Main\Grid\Column\Editable\ListConfig` с вариантами.
- Метод создает настройку по типу колонки в момент вызова. Если потом сменить тип методом [setType](set-type.md) или идентификатор методом [setId](set-id.md), настройка не изменится. Вызывайте `setEditable(true)` после них.
- Метод хранит переданный объект `Editable\Config`, а не его копию. Изменения объекта после вызова видны в колонке.
- Метод [Columns::prepareEditableColumnsValues](../columns/prepare-editable-columns-values.md) оставляет значения только тех колонок, которые можно редактировать.

## Примеры

**Пример 1.** Код разрешает редактировать колонку суммы и выводит настройку поля ввода:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column =
    (new Column('PRICE'))
        ->setType(Type::FLOAT)
        ->setEditable(true)
;

print_r($column->getEditable()->toArray());
```

Код выведет:

```text
Array
(
    [NAME] => PRICE
    [TYPE] => NUMBER
)
```

**Пример 2.** Код передает колонке настройку с подсказкой в пустом поле, а затем запрещает редактирование:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\Editable\Config;
use Bitrix\Main\Grid\Editor\Types;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config = new Config('DESCRIPTION', Types::TEXTAREA);
$config->setPlaceholder('Short description');

$column = new Column('DESCRIPTION');
$column->setEditable($config);

echo $column->getEditable()->getType() . PHP_EOL;

$column->setEditable(false);

var_dump($column->isEditable());
```

Код выведет:

```text
TEXTAREA
bool(false)
```

## Смотрите также

- [Grid\Column\Editable\Config](../editable/config/index.md)
- [Column::getEditable](get-editable.md)
- [Column::isEditable](is-editable.md)
- [Редактировать строки в таблице](../../../../../ui/main-ui-grid.md#inline-edit)
