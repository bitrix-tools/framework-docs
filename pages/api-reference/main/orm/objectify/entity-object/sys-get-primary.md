---
title: Получить первичный ключ EntityObject::sysGetPrimary
description: Метод EntityObject::sysGetPrimary возвращает значения первичного ключа объекта массивом. Ядро вызывает метод, когда код читает свойство primary объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::sysGetPrimary` возвращает значения первичного ключа объекта массивом `имя поля => значение`. Порядок полей — как в [Entity::getPrimaryArray](../../entity/get-primary-array.md).

Ядро вызывает метод само, когда код читает свойство `$object->primary`. Через это свойство методы [save](save.md) и [delete](delete.md) объекта передают ключ в [DataManager::update](../../data/data-manager/update.md) и [DataManager::delete](../../data/data-manager/delete.md). В коде приложения свойство `primary` и метод `sysGetPrimary` равнозначны.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
public function sysGetPrimary()
```

## Возвращаемое значение

Метод возвращает массив значений первичного ключа. Метод берет каждое значение так же, как `sysGetValue`, — сначала несохраненное, затем прочитанное из базы данных. Если у поля нет значения, в массиве будет `null`.

Чтобы проверить, что все значения ключа заданы, используйте `sysHasPrimary`. Чтобы получить исключение при пустом ключе — `sysRequirePrimary`.

## Примеры

**Пример.** Код получает ключ нового объекта и объекта существующей записи. Объекты существуют только в памяти, поэтому таблица не нужна:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMeasureTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measures';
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

$newMeasure = DemoMeasureTable::createObject();
$measure = DemoMeasureTable::wakeUpObject(5);

echo json_encode($newMeasure->sysGetPrimary()) . ' ' . json_encode($measure->sysGetPrimary());
```

Код выведет `{"ID":null} {"ID":5}`.

## Смотрите также

- [EntityObject::sysGetPrimaryAsString](sys-get-primary-as-string.md)
- [Entity::getPrimaryArray](../../entity/get-primary-array.md)
