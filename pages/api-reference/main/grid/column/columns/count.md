---
title: Получить количество колонок Columns::count
description: Метод Grid\Column\Columns::count возвращает количество колонок в коллекции грида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Columns::count` возвращает количество колонок. PHP вызывает его, когда код передает коллекцию в функцию `count`.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Columns`:

```php
final public function count(): int
```

## Возвращаемое значение

Метод возвращает размер массива из метода [getColumns](get-columns.md). Колонки, которые скрыл пользователь, тоже входят в это число, потому что коллекция не читает настройки пользователя.

## Примеры

**Пример.** Код выводит количество колонок двумя способами:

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

echo $columns->count() . ' ' . count($columns);
```

Код выведет `3 3`.

## Смотрите также

- [Columns::getIterator](get-iterator.md)
- [Columns::getColumns](get-columns.md)
