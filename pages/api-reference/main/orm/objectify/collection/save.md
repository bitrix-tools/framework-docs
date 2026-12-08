---
title: Сохранить коллекцию Collection::save
description: Метод Collection::save добавляет в базу данных новые объекты коллекции и сохраняет измененные.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::save` записывает в базу данных объекты коллекции:

- новые объекты добавляет одним вызовом [DataManager::addMulti](../../data/data-manager/add-multi.md),
- измененные объекты сохраняет одним запросом [DataManager::updateMulti](../../data/data-manager/update-multi.md), если у всех объектов изменились одни и те же поля на одни и те же значения, иначе вызывает [save](../entity-object/save.md) каждого объекта.

Метод пропускает объекты без изменений и не удаляет объекты, которые убрал метод [remove](remove.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function save($ignoreEvents = false)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| ignoreEvents | `bool` | Отключает события ORM при добавлении и общем обновлении, если `true`. Метод `save` объекта всегда отправляет события. По умолчанию — `false`. С событиями метод записывает два и больше новых объекта с автоинкрементным ключом отдельными запросами, и PHP выдает уведомление `E_USER_NOTICE` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает результат операции. Класс результата зависит от того, что сохраняет метод:

| Что сохраняет метод | Результат |
| --- | --- |
| Только новые объекты | `Bitrix\Main\ORM\Data\AddResult` из `addMulti` |
| Измененные объекты одним запросом | `Bitrix\Main\ORM\Data\UpdateResult` из `updateMulti` |
| Измененные объекты по одному | Результат добавления, если были новые объекты, иначе `Bitrix\Main\ORM\Data\Result`. Метод добавляет в него ошибки каждого объекта |
| Ничего | Пустой успешный `Bitrix\Main\ORM\Data\Result` |

Метод не выбрасывает ошибки проверки полей, а возвращает их в результате. Проверяйте результат методом `isSuccess`.

## Особенности

- После сохранения новые объекты остаются в состоянии нового объекта. Повторный вызов `save` добавит их записи еще раз.
- Если новых объектов два и больше, объекты не получают первичный ключ записи. Чтобы работать с записями дальше, выберите их заново, например через [Result::fetchCollection](../../query/result/fetch-collection.md). Если новый объект один, он получает ключ, но в коллекции остается под хешем объекта. Поэтому [hasByPrimary](has-by-primary.md) и [getByPrimary](get-by-primary.md) по этому ключу его не находят.
- Если в коллекции есть и новые, и измененные объекты, а метод сохраняет изменения одним запросом, результат обновления заменяет результат добавления. Ошибки добавления в итоговый результат не попадают.
- Метод не снимает отметки [add](add.md) и [remove](remove.md). Поэтому [filter](filter.md) выбрасывает исключение и после сохранения.

## Примеры

**Пример.** Код выбирает записи коллекцией, меняет поле `NAME` у всех объектов и сохраняет коллекцию. Изменения одинаковые, поэтому метод выполняет один запрос. Блок `finally` удаляет временную таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_col_units';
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
    DemoUnitTable::add(['CODE' => 'kg']);
    DemoUnitTable::add(['CODE' => 'g']);

    $units =
        DemoUnitTable::query()
            ->setSelect(['ID', 'CODE'])
            ->fetchCollection()
    ;

    foreach ($units as $unit)
    {
        $unit->setName('mass');
    }

    $result = $units->save();

    $names =
        DemoUnitTable::query()
            ->setSelect(['NAME'])
            ->fetchCollection()
            ->getNameList()
    ;

    echo get_class($result) . ' ' . implode(',', $names);
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `Bitrix\Main\ORM\Data\UpdateResult mass,mass`.

## Смотрите также

- [EntityObject::save](../entity-object/save.md)
- [DataManager::addMulti](../../data/data-manager/add-multi.md)
- [DataManager::updateMulti](../../data/data-manager/update-multi.md)
- [Коллекции](../../../../../orm/collections.md)
