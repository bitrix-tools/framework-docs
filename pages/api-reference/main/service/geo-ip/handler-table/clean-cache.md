---
title: Очистить кеш настроек и геоданных HandlerTable::cleanCache
description: Метод HandlerTable::cleanCache очищает кеш выборок HandlerTable и кеш геоданных Manager. Методы add, update и delete вызывают его сами.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HandlerTable::cleanCache` очищает два кеша:

- кеш выборок `HandlerTable` — как [DataManager::cleanCache](../../../orm/data/data-manager/clean-cache.md),
- кеш геоданных `Manager` — как [Manager::cleanCache](../manager/clean-cache.md).

Методы `add`, `update` и `delete` вызывают его после записи. Вызывайте метод сами, если код меняет записи настроек в обход ORM, например прямым SQL-запросом. Класс `Manager` читает настройки обработчиков с кешем и до очистки кеша такие изменения не видит.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\HandlerTable`:

```php
public static function cleanCache(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код меняет сортировку обработчика `MaxMind` прямым SQL-запросом и читает ее из кеша до и после очистки. Блок `finally` возвращает исходную сортировку. Если записи `MaxMind` нет, код выводит сообщение и ничего не меняет:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Service\GeoIp\HandlerTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function getMaxMindSort(): ?int
{
    $row = HandlerTable::getList([
        'select' => ['SORT'],
        'filter' => ['=CLASS_NAME' => '\Bitrix\Main\Service\GeoIp\MaxMind'],
        'cache' => ['ttl' => 3600],
    ])->fetch();

    return $row ? (int)$row['SORT'] : null;
}

function setMaxMindSortBySql(int $sort): void
{
    $connection = Application::getConnection();
    $helper = $connection->getSqlHelper();

    $connection->queryExecute(
        'UPDATE ' . $helper->quote(HandlerTable::getTableName())
        . ' SET ' . $helper->quote('SORT') . ' = ' . $sort
        . ' WHERE ' . $helper->quote('CLASS_NAME') . " = '"
        . $helper->forSql('\Bitrix\Main\Service\GeoIp\MaxMind') . "'"
    );
}

$initialSort = getMaxMindSort();

if ($initialSort === null)
{
    echo 'Запись обработчика MaxMind не найдена';
}
else
{
    try
    {
        setMaxMindSortBySql($initialSort + 5);
        echo 'До cleanCache: ' . getMaxMindSort() . "\n";

        HandlerTable::cleanCache();
        echo 'После cleanCache: ' . getMaxMindSort() . "\n";
    }
    finally
    {
        setMaxMindSortBySql($initialSort);
        HandlerTable::cleanCache();
    }
}
```

На сайте с сортировкой `MaxMind` после установки код выведет:

```text
До cleanCache: 110
После cleanCache: 115
```

До очистки выборка вернула значение из кеша, после очистки — из базы данных.

## Смотрите также

- [DataManager::cleanCache](../../../orm/data/data-manager/clean-cache.md)
- [Manager::cleanCache](../manager/clean-cache.md)
