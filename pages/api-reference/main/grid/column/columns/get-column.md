---
title: Получить колонку по идентификатору Columns::getColumn
description: Метод Grid\Column\Columns::getColumn возвращает колонку грида по идентификатору или null, если такой колонки нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Columns::getColumn` находит колонку по идентификатору. Через полученный объект прочитайте или измените настройки колонки до вывода грида.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Columns`:

```php
final public function getColumn(string $id): ?Column
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `string` | Задает идентификатор колонки. Метод учитывает регистр |

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Grid\Column\Column](../column/index.md) или `null`, если в коллекции нет колонки с таким идентификатором.

Метод возвращает тот же объект, который хранит коллекция. Остальные методы коллекции учитывают изменения этого объекта.

## Примеры

**Пример.** Код меняет название колонки и проверяет колонку, которой нет в коллекции:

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

$columns->getColumn('TITLE')?->setName('Unit title');

echo $columns->getColumn('TITLE')?->getName() . PHP_EOL;
var_dump($columns->getColumn('PRICE'));
```

Код выведет `Unit title`, затем `NULL`.

## Смотрите также

- [Columns::getColumns](get-columns.md)
