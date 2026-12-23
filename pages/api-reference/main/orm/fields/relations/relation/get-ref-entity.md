---
title: Получить связанную сущность Relation::getRefEntity
description: Метод Relation::getRefEntity возвращает объект Entity связанной сущности, получает его по имени при первом вызове и запоминает в поле.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Relation::getRefEntity` возвращает объект `Bitrix\Main\ORM\Entity` связанной сущности. При первом вызове метод получает сущность по имени, а повторный вызов возвращает запомненный объект.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\Relation`:

```php
public function getRefEntity()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\ORM\Entity` связанной сущности. Пока свойство поля не заполнено, метод получает сущность методом `Entity::getInstance` и записывает ее в поле. Дальше метод возвращает то же значение без повторного получения.

## Особенности

Если в поле записан класс объекта сущности, метод заменяет имя на класс сущности из свойства `$dataClass` этого объекта. Поэтому после первого вызова метод `getRefEntityName` возвращает уже другое имя.

Если по имени не находится класс, вызов прерывается ошибкой `Error` с текстом `Class "\DemoMissingGroupTable" not found`. Ошибку создает загрузчик PHP, метод `getRefEntity` ее не бросает.

Докблок метода объявляет исключения `\Bitrix\Main\ArgumentException` и `\Bitrix\Main\SystemException`.

## Примеры

**Пример.** Код создает поле связи с классом объекта демо-сущности и выводит класс сущности, которую вернул метод:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\Relations\Reference;
use Bitrix\Main\ORM\Query\Join;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitGroupTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_unit_group';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary(),
        ];
    }
}

$objectClass = DemoUnitGroupTable::getEntity()->getObjectClass();
$field = new Reference('GROUP', $objectClass, Join::on('this.GROUP_ID', 'ref.ID'));

echo $field->getRefEntity()->getDataClass();
```

Код выведет `\DemoUnitGroupTable`.

## Смотрите также

- [Relation::getRefEntityName](get-ref-entity-name.md)
- [Reference](../reference/index.md)
