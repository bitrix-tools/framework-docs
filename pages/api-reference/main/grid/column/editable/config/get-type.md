---
title: Получить тип поля ввода Config::getType
description: Метод Grid\Column\Editable\Config::getType возвращает тип поля ввода редактируемой колонки грида — константу класса Grid\Editor\Types.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Config::getType` возвращает тип поля ввода. Скрипт грида по типу выбирает поле для ячейки — строку, число, флажок, дату или другое.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Editable\Config`:

```php
public function getType(): string
```

## Возвращаемое значение

Метод возвращает тип, который передали в [конструктор](construct.md). Если тип не передали, метод возвращает `TEXT` — значение константы `Bitrix\Main\Grid\Editor\Types::TEXT`.

Типы полей ввода отличаются от типов колонки. Например, у колонки тип `double`, а у поля ввода — `NUMBER`. Соответствие типов — на странице [Column::setEditable](../../column/set-editable.md).

## Примеры

**Пример.** Код выводит тип поля ввода, которое колонка создала по своему типу:

```php
<?php
use Bitrix\Main\Grid\Column\Column;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$column = new Column('CREATED', [
    'type' => Type::DATE,
    'editable' => true,
]);

echo $column->getType() . ' -> ' . $column->getEditable()->getType();
```

Код выведет `date -> DATE`.

## Смотрите также

- [Config::__construct](construct.md)
- [Column::setEditable](../../column/set-editable.md)
