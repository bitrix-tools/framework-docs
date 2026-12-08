---
title: Получить первичный ключ UpdateResult::getPrimary
description: Метод UpdateResult::getPrimary возвращает первичный ключ измененной записи массивом имя поля => значение или null, если ключ не сохранен.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UpdateResult::getPrimary` возвращает первичный ключ измененной записи в том виде, в каком его сохранили в результат. Метод [getId](get-id.md) возвращает значение ключа из одного поля.

Сигнатура метода в классе `Bitrix\Main\ORM\Data\UpdateResult`:

```php
public function getPrimary()
```

## Возвращаемое значение

После успешного [DataManager::update](../data-manager/update.md) метод возвращает массив `имя поля => значение`, например `['ID' => 1]`. Для составного ключа в массиве несколько элементов.

Если ключ не сохранен, метод возвращает `null`. Так бывает в нескольких случаях:

- изменение завершилось ошибкой,
- обработчики событий убрали все поля, и записывать нечего,
- `DataManager::updateMulti` изменил две и более записи,
- код вызвал метод `save` у объекта ORM без изменений.

Метод возвращает значение без проверки. Если ключ задали методом [setPrimary](set-primary.md) не массивом, метод вернет это значение как есть.

## Примеры

**Пример.** Код изменяет одну запись, затем две записи методом `updateMulti` и выводит первичный ключ каждого результата. Блок `finally` удаляет таблицу:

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
    $kg = DemoUnitTable::add(['CODE' => 'kg', 'NAME' => 'Kilogram'])->getId();
    $lb = DemoUnitTable::add(['CODE' => 'lb', 'NAME' => 'Pound'])->getId();

    $result = DemoUnitTable::update($kg, ['NAME' => 'Kilogram (SI)']);
    var_dump($result->getPrimary());

    $result = DemoUnitTable::updateMulti([$kg, $lb], ['NAME' => 'Mass unit']);
    var_dump($result->isSuccess(), $result->getPrimary());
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
bool(true)
NULL
```

## Смотрите также

- [UpdateResult::getId](get-id.md)
- [UpdateResult::setPrimary](set-primary.md)
- [DataManager::updateMulti](../data-manager/update-multi.md)
