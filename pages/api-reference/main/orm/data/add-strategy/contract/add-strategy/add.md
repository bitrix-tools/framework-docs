---
title: Записать строку AddStrategy::add
description: Метод AddStrategy::add записывает в таблицу ORM-класса одну подготовленную строку и возвращает объект AddedData со значением автоинкремента.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AddStrategy::add` записывает в таблицу одну строку. Метод [DataManager::add](../../../data-manager/add.md) вызывает его после событий `OnBeforeAdd` и `OnAdd`, проверки полей и модификаторов сохранения. Реализация решает, как записать строку — обычным `INSERT`, `INSERT IGNORE` или с изменением существующей строки.

Сигнатура метода в интерфейсе `Bitrix\Main\ORM\Data\AddStrategy\Contract\AddStrategy`:

```php
public function add(array $dbFields): AddedData;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| dbFields\* | `array` | Задает строку в виде `имя колонки => значение`. Ключи — имена колонок таблицы, а не полей ORM. Значения прошли модификаторы сохранения полей |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\ORM\Data\AddStrategy\AddedData`. Свойства объекта — в разделе [Результат стратегии](index.md#result).

Метод `DataManager::add` берет из результата значение автоинкремента и строит по нему первичный ключ записи. Если `id` равен `0`, метод берет первичный ключ из переданных полей. Если `isDBChanged` равен `false`, метод не очищает кеш выборок ORM-класса.

Что возвращают реализации:

| Реализация | `id` | `isDBChanged` |
| --- | --- | --- |
| `Insert` | Значение автоинкремента новой строки | Всегда `true` |
| `InsertIgnore` | Значение автоинкремента новой строки. Если строка с таким ключом уже была, — значение автоинкремента этой строки. Без автоинкремента — `0` | `true`, если запрос изменил таблицу |
| `Merge` | Значение автоинкремента новой строки. Если строка с таким ключом уже была, — значение автоинкремента этой строки. Без автоинкремента — `0` | `true`, если запрос изменил таблицу |

## Особенности

- В MySQL стратегия `Merge` строит запрос, только если в строке есть хотя бы одна колонка вне уникального ключа. Иначе она передает драйверу пустой запрос, и PHP выбрасывает `ValueError`.
- Метод `DataManager::add` не перехватывает исключения базы данных, например `Bitrix\Main\DB\SqlQueryException` для повторяющегося ключа в стратегии `Insert`.

## Примеры

**Пример.** Стратегия `DemoDefaultNameStrategy` дополняет строку колонкой `NAME`, если ее не передали, и записывает строку стратегией `Insert`. Модуль `rest` так же дополняет строки перед записью. Блок `finally` удаляет таблицу:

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

final class DemoDefaultNameStrategy implements AddStrategy
{
    private Insert $insert;

    public function __construct(Entity $entity)
    {
        $this->insert = new Insert($entity);
    }

    public function add(array $dbFields): AddedData
    {
        return $this->insert->add($dbFields + ['NAME' => $dbFields['CODE']]);
    }

    public function addMulti(array $multiDbFields): AddedMultiData
    {
        foreach ($multiDbFields as &$dbFields)
        {
            $dbFields += ['NAME' => $dbFields['CODE']];
        }
        unset($dbFields);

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
            new StringField('NAME'),
        ];
    }

    protected static function getAddStrategy(): AddStrategy
    {
        return new DemoDefaultNameStrategy(static::getEntity());
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $id = DemoUnitTable::add(['CODE' => 'kg'])->getId();
    $row = DemoUnitTable::getRowById($id);

    echo $row['ID'] . ': ' . $row['CODE'] . ', ' . $row['NAME'];
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `1: kg, kg`.

## Смотрите также

- [AddStrategy::addMulti](add-multi.md)
- [DataManager::add](../../../data-manager/add.md)
- [AddResult](../../../add-result/index.md)
