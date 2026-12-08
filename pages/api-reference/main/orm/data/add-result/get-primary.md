---
title: Получить первичный ключ AddResult::getPrimary
description: Метод AddResult::getPrimary возвращает первичный ключ добавленной записи массивом имя поля => значение или null, если запись не добавлена.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AddResult::getPrimary` возвращает первичный ключ добавленной записи в том виде, в каком его сохранили в результат. Для ключа из одного поля значение возвращает метод [getId](get-id.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Data\AddResult`:

```php
public function getPrimary()
```

## Возвращаемое значение

После успешного [DataManager::add](../data-manager/add.md) метод возвращает массив `имя поля => значение`, например `['ID' => 1]`. Для составного ключа в массиве несколько элементов.

Если ключ не сохранен, метод возвращает `null`. Так бывает, если запись не добавлена, и после `DataManager::addMulti` с двумя и более записями.

Метод возвращает значение без проверки. Если ключ задали методом [setPrimary](set-primary.md) не массивом, метод вернет это значение как есть.

## Примеры

**Пример.** Код добавляет запись и выводит первичный ключ. Блок `finally` удаляет таблицу:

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
        var_dump($result->getPrimary());
    }
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
array(1) {
  ["ID"]=>
  int(1)
}
```

## Смотрите также

- [AddResult::getId](get-id.md)
- [AddResult::setPrimary](set-primary.md)
