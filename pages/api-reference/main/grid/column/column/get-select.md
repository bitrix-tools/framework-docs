---
title: Получить поля для запроса Column::getSelect
description: Метод Grid\Column\Column::getSelect возвращает поля, которые нужны колонке грида в запросе данных, по умолчанию — идентификатор колонки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Column::getSelect` возвращает поля, которые колонка читает из данных. Метод [Columns::getSelect](../columns/get-select.md) вызывает его у каждой нужной колонки и объединяет результаты.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Column`:

```php
public function getSelect(): array
```

## Возвращаемое значение

Метод возвращает массив, который передали в метод [setSelect](set-select.md) или в ключ `select` конструктора. Если поля не задали, метод возвращает массив из одного элемента — идентификатора, который передали в [конструктор](construct.md).

## Особенности

Метод [setId](set-id.md) не меняет поля для запроса. После смены идентификатора метод `getSelect` возвращает поле со старым идентификатором.

## Примеры

**Пример.** Код выводит поля колонки по умолчанию и колонки с ключом `select`:

```php
<?php
use Bitrix\Main\Grid\Column\Column;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$title = new Column('TITLE');
$owner = new Column('OWNER', ['select' => ['OWNER_ID', 'OWNER_NAME']]);

echo implode(', ', $title->getSelect()) . PHP_EOL;
echo implode(', ', $owner->getSelect());
```

Код выведет:

```text
TITLE
OWNER_ID, OWNER_NAME
```

## Смотрите также

- [Column::setSelect](set-select.md)
- [Columns::getSelect](../columns/get-select.md)
