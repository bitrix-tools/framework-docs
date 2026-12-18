---
title: Grid\Column\Editable\Config — настройка редактируемой колонки грида
description: Класс Bitrix\Main\Grid\Column\Editable\Config описывает поле ввода, которое грид выводит в ячейке колонки при редактировании строки, — имя поля, тип, подсказку и доступность.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Column\Editable`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Config` описывает поле ввода, которое грид выводит в ячейке колонки при редактировании строки. Настройка задает имя поля, тип поля ввода, подсказку в пустом поле, доступность поля и переносы строк в многострочном поле.

Передайте объект `Config` в метод [Column::setEditable](../../column/set-editable.md) или в ключ `editable` конструктора [Column](../../column/index.md). Метод [Column::getEditable](../../column/get-editable.md) возвращает настройку колонки. Вызов `setEditable(true)` создает объект `Config` сам — по идентификатору и типу колонки.

Создайте свой объект `Config`, если тип поля ввода отличается от типа колонки, например для текстовой колонки нужно многострочное поле `TEXTAREA`. Свой объект нужен и для подсказки в пустом поле или запрета ввода.

Компонент `main.ui.grid` передает в скрипт грида массив из метода [toArray](to-array.md). Ключи массива совпадают с ключами массива `editable` в описании колонки-массива. Подробнее — в разделе [Редактировать строки в таблице](../../../../../../ui/main-ui-grid.md#inline-edit) статьи о гриде.

Методы `set*` возвращают тот же объект, поэтому вызовы можно объединить в цепочку.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает настройку поля ввода по имени и типу | |
| [getType](get-type.md) | Возвращает тип поля ввода | |
| [setName](set-name.md) | Задает имя поля | |
| [getName](get-name.md) | Возвращает имя поля | |
| [setPlaceholder](set-placeholder.md) | Задает подсказку в пустом поле | |
| [setDisabled](set-disabled.md) | Делает поле недоступным или доступным для ввода | |
| [setAllowLineBreaks](set-allow-line-breaks.md) | Разрешает переносы строк в поле `TEXTAREA` | |
| [getAllowLineBreaks](get-allow-line-breaks.md) | Проверяет, разрешены ли переносы строк | |
| [toArray](to-array.md) | Возвращает настройку массивом для скрипта грида | |

## Наследники {#inheritance}

В пространстве имен `Bitrix\Main\Grid\Column\Editable` есть наследники `Config` для полей ввода с дополнительными данными. Каждый наследник задает тип поля ввода в конструкторе и дополняет массив [toArray](to-array.md).

| Класс | Тип поля ввода | Что добавляет |
| --- | --- | --- |
| `ListConfig` | `DROPDOWN` или `MULTISELECT` | Варианты списка в формате `[значение => подпись]` и подпись пустого значения |
| `MoneyConfig` | `MONEY` | Список валют |
| `RangeConfig` | `RANGE` | Минимум, максимум и шаг |
| `CustomConfig` | `CUSTOM` | HTML поля ввода |

## Примеры

**Пример.** Код задает колонке описания многострочное поле ввода с подсказкой:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\Editable\Config;
use Bitrix\Main\Grid\Editor\Types;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$config =
    (new Config('DESCRIPTION', Types::TEXTAREA))
        ->setPlaceholder('Short description')
;

$column = new Column('DESCRIPTION', [
    'name' => 'Description',
    'editable' => $config,
]);

print_r($column->getEditable()->toArray());
```

Код выведет:

```text
Array
(
    [NAME] => DESCRIPTION
    [TYPE] => TEXTAREA
    [PLACEHOLDER] => Short description
)
```

## Смотрите также

- [Grid\Column\Column](../../column/index.md)
- [Column::setEditable](../../column/set-editable.md)
- [Columns::prepareEditableColumnsValues](../../columns/prepare-editable-columns-values.md)
- [Грид main.ui.grid](../../../../../../ui/main-ui-grid.md)
