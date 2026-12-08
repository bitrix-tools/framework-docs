---
title: Включить поле в первичный ключ ScalarField::configurePrimary
description: Метод ScalarField::configurePrimary включает поле в первичный ключ ORM-класса. По первичному ключу ORM находит запись при изменении и удалении.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::configurePrimary` включает поле в первичный ключ. По первичному ключу ORM находит запись в методах `update`, `delete`, `getByPrimary`. Если метод вызван у нескольких полей, первичный ключ получается составным.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function configurePrimary($value = true)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| value | `bool` | Включает поле в первичный ключ при `true` и исключает при `false`. Метод приводит значение к `bool`. По умолчанию — `true` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Объект `Entity` собирает первичный ключ, когда добавляет поле из `getMap`. Список полей ключа возвращает метод [Entity::getPrimaryArray](../../entity/get-primary-array.md).
- Метод [Entity::createDbTable](../../entity/create-db-table.md) добавляет колонку поля в `PRIMARY KEY` таблицы.
- Если значение ключа создает база данных, добавьте [configureAutocomplete](configure-autocomplete.md). Без него при вызове метода `add` передайте значение ключа в данных записи.
- Если значения ключа нет и база данных не вернула идентификатор, метод `add` выбрасывает `Bitrix\Main\ArgumentException` с текстом ``Primary `CODE` was not found when trying to query DemoUnit row.``. Исключение возникает после запроса `INSERT`. В строгом режиме MySQL запрос `INSERT` без значения ключа завершится ошибкой базы данных раньше.

## Примеры

**Пример.** Код описывает таблицу с первичным ключом по строковому полю `CODE` и выводит поле ключа и запрос на создание таблицы. Таблицу код не создает:

```php
<?php
use Bitrix\Main\ORM\Data\DataManager;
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
            (new StringField('CODE'))->configurePrimary(),
            new StringField('NAME'),
        ];
    }
}

$entity = DemoUnitTable::getEntity();

echo $entity->getPrimary() . "\n";
echo $entity->compileDbTableStructureDump()[0];
```

На соединении без параметра `engine` код выведет:

```text
CODE
CREATE TABLE IF NOT EXISTS `demo_api_units` (`CODE` varchar(255) NOT NULL, `NAME` varchar(255) NOT NULL, PRIMARY KEY(`CODE`))
```

## Смотрите также

- [ScalarField::isPrimary](is-primary.md)
- [ScalarField::configureAutocomplete](configure-autocomplete.md)
- [Entity::getPrimary](../../entity/get-primary.md)
