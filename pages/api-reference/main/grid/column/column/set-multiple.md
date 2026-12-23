---
title: Отметить колонку как множественную Column::setMultiple
description: Метод Grid\Column\Column::setMultiple отмечает колонку грида как множественную — колонку поля с несколькими значениями.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::setMultiple` отмечает колонку как множественную — колонку поля, у которого может быть несколько значений. Например, провайдер пользовательских полей [UfColumnsProvider](../data-provider/uf-columns-provider/index.md) отмечает так колонки множественных полей.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function setMultiple(bool $multiple): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| multiple\* | `bool` | Задает признак. Значение `true` отмечает колонку как множественную |

## Возвращаемое значение

Метод возвращает тот же объект `Column`, поэтому вызовы можно объединить в цепочку.

## Особенности

Признак только описывает колонку. Компонент `main.ui.grid` и классы грида модуля `main` его не читают. Признак нужен коду приложения, например сборщику строк, который выводит несколько значений в ячейке.

## Примеры

**Пример.** Код отмечает колонку тегов как множественную:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column =
    (new Column('TAGS'))
        ->setType(Type::TAGS)
        ->setMultiple(true)
;

var_dump($column->isMultiple());
```

Код выведет `bool(true)`.

## Смотрите также

- [Column::isMultiple](is-multiple.md)
