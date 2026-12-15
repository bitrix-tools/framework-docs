---
title: Получить колонки провайдера DataProvider::prepareColumns
description: Абстрактный метод Grid\Column\DataProvider::prepareColumns возвращает колонки грида, которые описывает провайдер.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DataProvider::prepareColumns` возвращает колонки провайдера. Метод абстрактный — реализуйте его в наследнике. Коллекция [Columns](../columns/index.md) вызывает метод сама при первом обращении к колонкам.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\DataProvider`:

```php
abstract public function prepareColumns(): array;
```

## Возвращаемое значение

Метод возвращает массив объектов `Bitrix\Main\Grid\Column\Column`. Ключи необязательны, потому что коллекция берет идентификатор из объекта колонки. Если колонок нет, верните пустой массив.

## Особенности

- Защищенные методы `createColumn` и `createColumns` создают колонки из массивов параметров. Параметры описаны на странице [DataProvider](index.md).
- Метод `createColumns` возвращает массив со строковыми ключами. Если код вызывает [Columns::getSelect](../columns/get-select.md) с аргументом `providers`, верните результат через `array_values`. Иначе `getSelect` выбросит `ArgumentCountError`.

## Примеры

**Пример.** Провайдер создает две колонки и настраивает одну из них методами объекта `Column`:

```php
<?php
use Bitrix\Main\Grid\Column\DataProvider;
use Bitrix\Main\Grid\Column\Type;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitColumnsProvider extends DataProvider
{
    public function prepareColumns(): array
    {
        $id = $this->createColumn('ID', [
            'name' => 'ID',
            'type' => Type::INT,
        ]);

        $owner = $this->createColumn('OWNER');
        $owner
            ->setName('Owner')
            ->setSelect(['OWNER_ID', 'OWNER_NAME'])
            ->setDefault(true)
        ;

        return [$id, $owner];
    }
}

$provider = new DemoUnitColumnsProvider();

foreach ($provider->prepareColumns() as $column)
{
    echo $column->getId() . ': ' . implode(', ', $column->getSelect()) . PHP_EOL;
}
```

Код выведет строки `ID: ID` и `OWNER: OWNER_ID, OWNER_NAME`.

## Смотрите также

- [Columns::__construct](../columns/construct.md)
- [Columns::getSelect](../columns/get-select.md)
