---
title: Задать тип Column::setType
description: Метод Grid\Column\Column::setType задает тип колонки грида — константу класса Grid\Column\Type.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::setType` задает тип колонки. Грид выбирает по типу поле ввода для редактирования и вывод ячейки, например теги для типа `tags`.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function setType(string $type): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| type\* | `string` | Задает тип колонки — константу класса `Bitrix\Main\Grid\Column\Type`. Метод удаляет пробелы по краям |

Константы класса `Type`:

| Константа | Значение |
| --- | --- |
| `TEXT` | `text` |
| `INT` | `int` |
| `FLOAT` | `double` |
| `NUMBER` | `number` |
| `CHECKBOX` | `checkbox` |
| `DATE` | `date` |
| `DROPDOWN` | `list` |
| `MULTISELECT` | `multiselect` |
| `MONEY` | `money` |
| `TAGS` | `tags` |
| `LABELS` | `labels` |
| `CUSTOM` | `custom` |

Константы `INPUT`, `CALENDAR`, `SELECT`, `FILE` и `HTML` повторяют типы колонок старого списка `CAdminListRow`.

## Возвращаемое значение

Метод возвращает тот же объект `Column`, поэтому вызовы можно объединить в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentNullException` | Аргумент `type` после удаления пробелов пустой или равен `'0'` |

## Особенности

- Метод не проверяет, есть ли такая константа в классе `Type`, и записывает любую непустую строку.
- Метод не меняет настройку редактирования. Если вызвать [setEditable](set-editable.md) со значением `true` до смены типа, поле ввода останется по старому типу. Вызовите `setEditable(true)` после `setType`.

## Примеры

**Пример.** Код делает колонку редактируемой, меняет тип и показывает, что поле ввода осталось прежним. Повторный вызов `setEditable(true)` создает настройку по новому типу:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('PRICE', ['editable' => true]);
$column->setType(Type::FLOAT);

echo $column->getType() . ' ' . $column->getEditable()->getType() . PHP_EOL;

$column->setEditable(true);

echo $column->getType() . ' ' . $column->getEditable()->getType();
```

Код выведет:

```text
double TEXT
double NUMBER
```

## Смотрите также

- [Column::getType](get-type.md)
- [Column::setEditable](set-editable.md)
