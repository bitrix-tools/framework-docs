---
title: Записать несколько строк AddStrategy::addMulti
description: Метод AddStrategy::addMulti записывает в таблицу ORM-класса несколько подготовленных строк одним запросом и возвращает объект AddedMultiData.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AddStrategy::addMulti` записывает в таблицу несколько строк. Метод [DataManager::addMulti](../../../data-manager/add-multi.md) вызывает его после событий, проверки полей и модификаторов сохранения всех строк. Реализации из ядра записывают строки одним запросом.

Сигнатура метода в интерфейсе `Bitrix\Main\ORM\Data\AddStrategy\Contract\AddStrategy`:

```php
public function addMulti(array $multiDbFields): AddedMultiData;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| multiDbFields\* | `array` | Задает список строк. Каждая строка — массив `имя колонки => значение`, как в параметре `dbFields` метода [add](add.md) |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\ORM\Data\AddStrategy\AddedMultiData`. Объект не содержит значений автоинкремента, только признак `isDBChanged`. Если признак равен `false`, метод `DataManager::addMulti` не очищает кеш выборок ORM-класса. Подробнее — в разделе [Результат стратегии](index.md#result).

## Особенности

Метод `DataManager::addMulti` вызывает `addMulti` стратегии не всегда:

- Для одной строки он вызывает метод [add](add.md).
- Если код не отключил события параметром `ignoreEvents` и у ORM-класса есть поле с автоинкрементом, он вызывает `add` для каждой строки отдельно. Для событий нужны значения автоинкремента, а один запрос их не возвращает. В этом случае класс `DataManager` вызывает `trigger_error` с уровнем `E_USER_NOTICE`.
- В остальных случаях он вызывает `addMulti` один раз для всех строк.

Поэтому своя стратегия должна одинаково менять строки в обоих методах.

Реализации из ядра по-разному обрабатывают строки с разным набором колонок:

| Реализация | Строки с разным набором колонок |
| --- | --- |
| `Insert` | Подходят. Порядок работы — на странице [Connection::addMulti](../../../../../db/connection/add-multi.md) |
| `InsertIgnore` | Подходят. Для колонки, которой нет в строке, метод подставляет `DEFAULT` |
| `Merge` | Не подходят. Метод берет колонки запроса и колонки для изменения из первой строки. Если в другой строке иное число колонок, база данных отклоняет запрос и метод выбрасывает `Bitrix\Main\DB\SqlQueryException`. Если число колонок то же, а имена другие, метод сортирует поля строки по имени, записывает значения в колонки первой строки по позиции и не сообщает об ошибке |

## Примеры

**Пример.** Стратегия `DemoTraceStrategy` выводит, какой метод вызвал `DataManager`. Код дважды добавляет по две записи методом `DataManager::addMulti`: сначала с событиями, затем без них. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\AddStrategy\AddedData;
use Bitrix\Main\ORM\Data\AddStrategy\AddedMultiData;
use Bitrix\Main\ORM\Data\AddStrategy\Contract\AddStrategy;
use Bitrix\Main\ORM\Data\AddStrategy\Insert;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Entity;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoTraceStrategy implements AddStrategy
{
    private Insert $insert;

    public function __construct(Entity $entity)
    {
        $this->insert = new Insert($entity);
    }

    public function add(array $dbFields): AddedData
    {
        echo 'add: ' . $dbFields['CODE'] . "\n";

        return $this->insert->add($dbFields);
    }

    public function addMulti(array $multiDbFields): AddedMultiData
    {
        echo 'addMulti: ' . implode(', ', array_column($multiDbFields, 'CODE')) . "\n";

        return $this->insert->addMulti($multiDbFields);
    }
}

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
            new StringField('CODE'),
        ];
    }

    protected static function getAddStrategy(): AddStrategy
    {
        return new DemoTraceStrategy(static::getEntity());
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    DemoUnitTable::addMulti([['CODE' => 'kg'], ['CODE' => 'g']]);
    DemoUnitTable::addMulti([['CODE' => 't'], ['CODE' => 'mg']], true);
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
add: kg
add: g
addMulti: t, mg
```

Первый вызов `addMulti` отправляет события, а у таблицы есть автоинкремент. Поэтому класс `DataManager` записал строки по одной методом `add`.

## Смотрите также

- [AddStrategy::add](add.md)
- [DataManager::addMulti](../../../data-manager/add-multi.md)
