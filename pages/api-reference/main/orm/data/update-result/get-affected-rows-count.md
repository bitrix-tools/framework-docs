---
title: Получить число измененных строк UpdateResult::getAffectedRowsCount
description: Метод UpdateResult::getAffectedRowsCount возвращает число строк, которые изменил запрос UPDATE, или null, если запрос не выполнялся.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UpdateResult::getAffectedRowsCount` возвращает число строк, которые изменил запрос `UPDATE`. Метод [setAffectedRowsCount](set-affected-rows-count.md) сохраняет значение сразу после запроса.

Сигнатура метода в классе `Bitrix\Main\ORM\Data\UpdateResult`:

```php
public function getAffectedRowsCount()
```

## Возвращаемое значение

Метод возвращает целое число `int` — сколько строк изменил запрос.

Если запрос не выполнялся, метод возвращает `null`. Так бывает, если изменение завершилось ошибкой или обработчики событий убрали все поля.

## Особенности

- Число дает соединение с базой данных. В MySQL оно учитывает только строки, в которых значение действительно поменялось. Если записать в поле то же значение, метод вернет `0`, хотя `isSuccess` вернет `true`.
- Для несуществующего первичного ключа метод тоже вернет `0`. Метод `DataManager::update` не проверяет, есть ли запись.
- `DataManager::updateMulti` обычно изменяет записи одним запросом, и метод возвращает общее число строк. Если обработчики событий задали записям разные значения, ORM изменяет каждую запись отдельным запросом. Тогда метод вернет число строк только последнего запроса.

## Примеры

**Пример.** Код записывает новое название, затем то же название еще раз и выводит число измененных строк. Блок `finally` удаляет таблицу:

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
    $id = DemoUnitTable::add(['CODE' => 'kg', 'NAME' => 'Kilogram'])->getId();

    $result = DemoUnitTable::update($id, ['NAME' => 'Kilogram (SI)']);
    var_dump($result->getAffectedRowsCount());

    $result = DemoUnitTable::update($id, ['NAME' => 'Kilogram (SI)']);
    var_dump($result->isSuccess(), $result->getAffectedRowsCount());
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
int(1)
bool(true)
int(0)
```

## Смотрите также

- [UpdateResult::setAffectedRowsCount](set-affected-rows-count.md)
- [DataManager::update](../data-manager/update.md)
- [DataManager::updateMulti](../data-manager/update-multi.md)
