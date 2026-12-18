---
title: Задать название Column::setName
description: Метод Grid\Column\Column::setName задает название колонки грида, которое компонент выводит в заголовке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::setName` задает название колонки. Компонент `main.ui.grid` выводит его в заголовке колонки.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function setName(?string $name): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string`, `null` | Задает название колонки. Значение `null` убирает название |

## Возвращаемое значение

Метод возвращает тот же объект `Column`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Если название — `null`, компонент `main.ui.grid` выводит в заголовке идентификатор колонки.
- Метод записывает строку как есть. Шаблон компонента `main.ui.grid` сам экранирует название при выводе заголовка.

## Примеры

**Пример.** Код задает название колонки и выводит его:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column =
    (new Column('TITLE'))
        ->setName('Title')
;

echo $column->getName();
```

Код выведет `Title`.

## Смотрите также

- [Column::getName](get-name.md)
- [Columns::getColumn](../columns/get-column.md)
