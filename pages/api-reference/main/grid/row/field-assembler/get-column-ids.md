---
title: Получить идентификаторы колонок FieldAssembler::getColumnIds
description: Метод Grid\Row\FieldAssembler::getColumnIds возвращает идентификаторы колонок, значения которых готовит сборщик.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FieldAssembler::getColumnIds` возвращает идентификаторы колонок сборщика. Вызывайте его в наследнике, когда переопределяете `prepareRow` или [prepareRows](prepare-rows.md), чтобы обработать только нужные колонки.

Сигнатура метода в классе `Bitrix\Main\Grid\Row\FieldAssembler`:

```php
final public function getColumnIds(): array
```

## Возвращаемое значение

Метод возвращает массив строк, который передали в конструктор. Для копии сборщика метод возвращает массив, который передали в метод [clone](clone.md).

## Примеры

**Пример.** Код создает сборщик `StringFieldAssembler` и выводит идентификаторы его колонок:

```php
<?php
use Bitrix\Main\Grid\Row\Assembler\Field\StringFieldAssembler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$assembler = new StringFieldAssembler(['TITLE', 'NOTE']);

echo implode(', ', $assembler->getColumnIds());
```

Код выведет `TITLE, NOTE`.

## Смотрите также

- [FieldAssembler::clone](clone.md)
- [FieldAssembler::prepareRows](prepare-rows.md)
