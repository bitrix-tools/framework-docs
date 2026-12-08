---
title: Получить объект ORM записи Result::getObject
description: Метод ORM\Data\Result::getObject возвращает объект ORM, с которым работала операция add или update, или null, если объект не сохранен в результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::getObject` возвращает объект ORM записи, с которой работала операция. После успешного `DataManager::add` или `update` объект содержит значения полей записи и ее первичный ключ.

Сигнатура метода в классе `Bitrix\Main\ORM\Data\Result`:

```php
public function getObject()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\ORM\Objectify\EntityObject`, сохраненный методом [setObject](set-object.md). Если объект не сохраняли, метод возвращает `null`.

Методы [DataManager::add](../data-manager/add.md) и [DataManager::update](../data-manager/update.md) сохраняют объект только при успешной записи. Если проверка полей нашла ошибки, метод `getObject` вернет `null`. Если в `update` не передали данных для изменения, результат успешный, но `getObject` вернет `null`. Метод `DataManager::delete` объект в результат не сохраняет.

Если запись сохранили методом `save` объекта ORM и метод добавил или изменил запись, `getObject` возвращает тот же объект, у которого вызвали `save`. Если в объекте не было изменений, `save` ничего не записывает и `getObject` возвращает `null`.

## Примеры

**Пример.** Код добавляет запись и читает идентификатор из объекта ORM. Блок `finally` удаляет таблицу:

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
    $result = DemoUnitTable::add(['CODE' => 'kg', 'NAME' => 'Kilogram']);
    if ($result->isSuccess())
    {
        $unit = $result->getObject();
        echo $unit->getId() . ' ' . $unit->getCode() . "\n";
    }

    $result = DemoUnitTable::add(['NAME' => 'No code']);
    var_dump($result->isSuccess(), $result->getObject());
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
1 kg
bool(false)
NULL
```

## Смотрите также

- [Result::setObject](set-object.md)
- [AddResult::getId](../add-result/get-id.md)
