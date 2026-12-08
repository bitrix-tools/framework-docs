---
title: Получить идентификатор добавленной записи AddResult::getId
description: Метод AddResult::getId возвращает значение первичного ключа новой записи, массив для составного ключа или null, если запись не добавлена.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AddResult::getId` возвращает идентификатор записи, которую добавил [DataManager::add](../data-manager/add.md). Идентификатор — значение первичного ключа, сохраненного в результате.

Сигнатура метода в классе `Bitrix\Main\ORM\Data\AddResult`:

```php
public function getId()
```

## Возвращаемое значение

Значение зависит от первичного ключа, сохраненного в результате:

- Ключ из одного поля — значение этого поля. Для автоинкрементного поля `ID` это целое число `int`.
- Составной ключ — массив `имя поля => значение`, как у [getPrimary](get-primary.md).
- Ключ не сохранен — `null`. Метод `DataManager::add` сохраняет ключ только при успешном добавлении, поэтому для недобавленной записи `getId` вернет `null`.

## Особенности

Метод `DataManager::addMulti` с двумя и более записями не сохраняет первичный ключ в результат. После такого вызова `getId` возвращает `null` даже при успехе.

## Примеры

**Пример.** Код добавляет запись и выводит ее идентификатор. Вторая запись без обязательного поля не добавляется. Для нее метод возвращает `null`, а код выводит код ошибки. Блок `finally` удаляет таблицу:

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
    var_dump($result->getId());

    $result = DemoUnitTable::add(['NAME' => 'No code']);
    if (!$result->isSuccess())
    {
        var_dump($result->getId());
        echo $result->getErrors()[0]->getCode();
    }
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
int(1)
NULL
BX_EMPTY_REQUIRED
```

## Смотрите также

- [AddResult::getPrimary](get-primary.md)
- [DataManager::add](../data-manager/add.md)
