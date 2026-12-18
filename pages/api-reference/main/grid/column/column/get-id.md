---
title: Получить идентификатор Column::getId
description: Метод Grid\Column\Column::getId возвращает идентификатор колонки грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::getId` возвращает идентификатор колонки. Коллекция [Columns](../columns/index.md) хранит колонки с этими идентификаторами в ключах массива.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function getId(): string
```

## Возвращаемое значение

Метод возвращает непустую строку без пробелов по краям — значение, которое передали в [конструктор](construct.md) или в метод [setId](set-id.md).

## Примеры

**Пример.** Код создает колонку и выводит ее идентификатор:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('TITLE');

echo $column->getId();
```

Код выведет `TITLE`.

## Смотрите также

- [Column::setId](set-id.md)
- [Columns::getColumn](../columns/get-column.md)
