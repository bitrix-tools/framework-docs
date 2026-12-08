---
title: Сохранить число измененных строк UpdateResult::setAffectedRowsCount
description: Метод UpdateResult::setAffectedRowsCount берет у соединения число строк, которые изменил последний запрос, и сохраняет его в результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UpdateResult::setAffectedRowsCount` сохраняет в результат число строк, которые изменил последний запрос соединения. Он получает число методом `getAffectedRowsCount` соединения. Метод `DataManager::update` вызывает его сразу после запроса `UPDATE`. Вызовите метод сами, если выполняете запрос своим кодом и возвращаете `UpdateResult`.

Сигнатура метода в классе `Bitrix\Main\ORM\Data\UpdateResult`:

```php
public function setAffectedRowsCount(Connection $connection)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| connection\* | `Bitrix\Main\DB\Connection` | Задает соединение, которое выполнило запрос |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Вызывайте метод сразу после своего запроса. Соединение хранит число строк только последнего запроса, и любой следующий запрос заменит это число.

## Примеры

**Пример.** Код изменяет две записи своим запросом и сохраняет число измененных строк в результат. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Data\UpdateResult;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            new StringField('NAME'),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    DemoUnitTable::add(['CODE' => 'kg', 'NAME' => 'Kilogram']);
    DemoUnitTable::add(['CODE' => 'lb', 'NAME' => 'Pound']);

    $connection = Application::getConnection();
    $connection->queryExecute('UPDATE demo_api_units SET NAME = UPPER(NAME)');

    $result = new UpdateResult();
    $result->setAffectedRowsCount($connection);

    echo $result->getAffectedRowsCount();
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `2`.

## Смотрите также

- [UpdateResult::getAffectedRowsCount](get-affected-rows-count.md)
- [DataManager::update](../data-manager/update.md)
