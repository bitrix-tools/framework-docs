---
title: Получить все колонки Columns::getColumns
description: Метод Grid\Column\Columns::getColumns возвращает массив всех колонок грида от всех провайдеров.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Columns::getColumns` возвращает все колонки коллекции массивом. Чтобы только обойти колонки, передайте в `foreach` саму коллекцию — так рекомендует описание метода в ядре.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\Columns`:

```php
final public function getColumns(): array
```

## Возвращаемое значение

Метод возвращает массив объектов `Bitrix\Main\Grid\Column\Column`. Ключи — идентификаторы колонок. Если провайдеров нет или они не вернули колонок, массив пуст.

Наследник `Columns` может изменить состав массива и ключи в защищенном методе `prepareColumns`.

## Особенности

При первом вызове метод собирает колонки от провайдеров и запоминает результат. Следующие вызовы возвращают те же объекты и не обращаются к провайдерам.

## Примеры

**Пример.** Код выбирает идентификаторы колонок, которые грид показывает по умолчанию:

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

$defaultColumns = array_filter(
    $columns->getColumns(),
    static function ($column)
    {
        return $column->isDefault();
    }
);

echo implode(', ', array_keys($defaultColumns));
```

Код выведет `TITLE, OWNER`.

## Смотрите также

- [Columns::getColumn](get-column.md)
- [Columns::getIterator](get-iterator.md)
