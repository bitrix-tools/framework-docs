---
title: Создать коллекцию колонок Columns::__construct
description: Конструктор Grid\Column\Columns создает коллекцию колонок грида из одного или нескольких провайдеров.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Columns::__construct` создает коллекцию из провайдеров колонок. Порядок провайдеров задает порядок колонок.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Columns`:

```php
public function __construct(DataProvider ...$providers)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| providers | `Bitrix\Main\Grid\Column\DataProvider` | Задает провайдеры колонок отдельными аргументами. Без аргументов коллекция пуста |

## Особенности

- Конструктор только запоминает провайдеры. Коллекция вызывает их метод [prepareColumns](../data-provider/prepare-columns.md) при первом обращении к колонкам.
- Коллекция хранит колонки провайдеров по имени класса. Если передать два объекта одного класса, в коллекцию попадут колонки только последнего из объектов, который вернул непустой набор.
- Если два провайдера вернули колонки с одним идентификатором, в коллекции останется колонка последнего провайдера на месте первой.

## Примеры

**Пример.** Код создает коллекцию из двух провайдеров и выводит идентификаторы колонок:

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

final class DemoPriceColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        return $this->createColumns([
            'PRICE' => [
                'name' => 'Price',
                'type' => Type::FLOAT,
            ],
        ]);
    }
}

$columns = new Columns(
    new DemoUnitColumnsProvider(),
    new DemoPriceColumnsProvider()
);

echo implode(', ', array_keys($columns->getColumns()));
```

Код выведет `ID, TITLE, OWNER, PRICE`.

## Смотрите также

- [Columns::getColumns](get-columns.md)
- [DataProvider::prepareColumns](../data-provider/prepare-columns.md)
