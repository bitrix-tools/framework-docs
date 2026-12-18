---
title: Создать колонку Column::__construct
description: Конструктор Grid\Column\Column создает колонку грида по идентификатору и массиву параметров — типу, названию, сортировке, полям для запроса и виду колонки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Column::__construct` создает колонку грида. Параметры колонки можно передать массивом или задать позже сеттерами. Провайдер колонок вызывает конструктор в защищенном методе `createColumn` — подробнее на странице [DataProvider](../data-provider/index.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function __construct(string $id, array $params = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

#|
|| Параметр | Тип | Описание ||
|| id\* | `string` | Задает идентификатор колонки. Конструктор передает его в метод [setId](set-id.md) ||
|| params | `array` | Задает параметры колонки. Основные ключи:

- `type` — тип колонки, константа класса `Bitrix\Main\Grid\Column\Type`. Пустое значение или отсутствие ключа — `Type::TEXT`,
- `name` — название колонки,
- `sort` — поле сортировки,
- `select` — массив полей для запроса данных. По умолчанию — массив из аргумента `id`,
- `default` — `true` показывает колонку по умолчанию,
- `necessary` — `true` добавляет поля колонки в запрос, даже если колонка скрыта,
- `editable` — `true`, `false` или объект [Editable\Config](../editable/config/index.md),
- `multiple` — `true` отмечает колонку как множественную.

Ключи вида колонки: `align`, `title`, `width`, `section_id`, `class`, `first_order`, `resizeable`, `prevent_default`, `sticked`, `sticked_side`, `shift`, `showname`, `color`, `iconUrl`, `iconTitle`, `hint`, `hintHtml`, `hintInteractivity`.

По умолчанию — пустой массив ||
|#

Конструктор передает ключи в сеттеры, например `name` — в [setName](set-name.md), `section_id` — в `setSection`, `class` — в `setCssClassName`. Ключи `name`, `sort`, `align`, `title`, `width`, `section_id`, `class` попадают в сеттеры всегда. Если такого ключа нет, сеттер получает `null`. Остальные ключи со значением `null`, кроме `type` и `select`, в сеттеры не попадают. Конструктор не проверяет лишние ключи и не сообщает о них.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentNullException` | Аргумент `id` после удаления пробелов по краям пустой или равен `'0'`, или ключ `type` содержит строку только из пробелов |
| `Bitrix\Main\ArgumentTypeException` | В ключе `editable` значение не `bool` и не объект `Editable\Config`, например массив |

## Особенности

- В отличие от массива колонки компонента `main.ui.grid`, ключ `editable` не принимает массив настроек. Настройку передайте объектом [Editable\Config](../editable/config/index.md).
- Конструктор удаляет пробелы по краям идентификатора, но в поля для запроса по умолчанию записывает аргумент `id` как есть. Для `' TITLE '` метод [getId](get-id.md) возвращает `TITLE`, а метод [getSelect](get-select.md) — `[' TITLE ']`. Передавайте идентификатор без пробелов.
- Значение `true` в ключе `editable` создает настройку редактирования по типу колонки. Конструктор задает тип раньше, поэтому настройка учитывает ключ `type`.
- Конструктор не проверяет типы значений. Сеттеры получают их с приведением типов PHP, поэтому строка `'N'` в ключах `default`, `necessary`, `multiple` превращается в `true`. Передавайте в эти ключи `true` или `false`.
- Если значение ключа `color` начинается с `#`, `rgb` или `hsl`, конструктор записывает его как цвет. Другое значение конструктор записывает как CSS-класс цвета.

## Примеры

**Пример.** Код создает редактируемую колонку с двумя полями для запроса и пробует передать в `editable` массив:

```php
<?php
use Bitrix\Main\ArgumentTypeException;
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('OWNER', [
    'type' => Type::TEXT,
    'name' => 'Owner',
    'sort' => 'OWNER_NAME',
    'select' => ['OWNER_ID', 'OWNER_NAME'],
    'default' => true,
    'editable' => true,
    'width' => 200,
]);

echo $column->getName() . ', ' . $column->getWidth() . ' px' . PHP_EOL;
echo implode(', ', $column->getSelect()) . PHP_EOL;
var_dump($column->isEditable());

try
{
    new Column('STATUS', ['editable' => ['TYPE' => 'DROPDOWN']]);
}
catch (ArgumentTypeException $exception)
{
    echo 'Parameter: ' . $exception->getParameter();
}
```

Код выведет:

```text
Owner, 200 px
OWNER_ID, OWNER_NAME
bool(true)
Parameter: editable
```

## Смотрите также

- [Column::setEditable](set-editable.md)
- [Column::setSelect](set-select.md)
- [Grid\Column\DataProvider](../data-provider/index.md)
