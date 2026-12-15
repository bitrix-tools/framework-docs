---
title: Получить итератор колонок Columns::getIterator
description: Метод Grid\Column\Columns::getIterator возвращает итератор, с которым коллекцию колонок можно обойти в foreach.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Columns::getIterator` возвращает итератор по колонкам. PHP вызывает его сам, когда код обходит коллекцию в `foreach`.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Columns`:

```php
final public function getIterator(): \ArrayIterator
```

## Возвращаемое значение

Метод возвращает объект `ArrayIterator`. Ключи — идентификаторы колонок, значения — объекты `Bitrix\Main\Grid\Column\Column`. Набор и порядок колонок совпадают с результатом метода [getColumns](get-columns.md).

## Примеры

**Пример.** Код обходит коллекцию и выводит идентификатор и тип каждой колонки:

```php
<?php
use Bitrix\Main\Grid\Column\Columns;
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return $this->createColumns([
            'ID' => [
                'name' => 'ID',
                'type' => Type::INT,
                'necessary' => true,
            ],
            'TITLE' => [
                'name' => 'Title',
                'default' => true,
                'editable' => true,
            ],
            'OWNER' => [
                'name' => 'Owner',
                'default' => true,
                'select' => ['OWNER_ID', 'OWNER_NAME'],
            ],
        ]);
    }
}

$columns = new Columns(new DemoUnitColumnsProvider());

foreach ($columns as $id => $column)
{
    echo $id . ' ' . $column->getType() . PHP_EOL;
}
```

Код выведет строки `ID int`, `TITLE text` и `OWNER text`.

## Смотрите также

- [Columns::getColumns](get-columns.md)
- [Columns::count](count.md)
