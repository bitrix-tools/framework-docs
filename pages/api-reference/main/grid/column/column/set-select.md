---
title: Задать поля для запроса Column::setSelect
description: Метод Grid\Column\Column::setSelect задает поля, которые нужны колонке грида в параметре select запроса данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::setSelect` задает поля, которые колонка читает из данных. Метод [Columns::getSelect](../columns/get-select.md) собирает поля колонок в список для параметра `select` метода `getList`.

Одна колонка может читать несколько полей. Например, колонке «Владелец» нужны идентификатор и имя владельца.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function setSelect(array $select): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| select\* | `array` | Задает список имен полей, например `['OWNER_ID', 'OWNER_NAME']`. Пустой массив означает, что колонке не нужны поля из запроса |

## Возвращаемое значение

Метод возвращает тот же объект `Column`, поэтому вызовы можно объединить в цепочку.

## Особенности

- Метод заменяет список полей целиком. Метод сам не добавляет идентификатор колонки.
- Метод не проверяет массив. Передавайте список без строковых ключей. Для массива со строковыми ключами, например псевдонимом `['OWNER_NAME' => 'OWNER.NAME']`, метод [Columns::getSelect](../columns/get-select.md) завершится ошибкой.

## Примеры

**Пример.** Код задает колонке `OWNER` два поля для запроса:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column =
    (new Column('OWNER'))
        ->setSelect(['OWNER_ID', 'OWNER_NAME'])
;

echo implode(', ', $column->getSelect());
```

Код выведет `OWNER_ID, OWNER_NAME`.

## Смотрите также

- [Column::getSelect](get-select.md)
- [Columns::getSelect](../columns/get-select.md)
- [Grid::getOrmSelect](../../grid/get-orm-select.md)
