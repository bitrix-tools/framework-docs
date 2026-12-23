---
title: Удалить объект EntityObject::delete
description: Метод EntityObject::delete удаляет запись объекта ORM, обрабатывает связи по их правилам удаления и переводит объект в состояние DELETED.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::delete` удаляет запись объекта методом [DataManager::delete](../../data/data-manager/delete.md). Перед удалением метод обрабатывает связи объекта по правилам удаления из описания полей.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
final public function delete()
```

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\ORM\Data\Result](../../data/result/index.md). Если `DataManager::delete` вернул ошибки, метод переносит их в этот результат. Ошибки сохранения связанных объектов по правилу `SET_NULL` тоже попадают в результат. Ошибки каскадного удаления по правилу `FOLLOW` в результат не попадают.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | У объекта нет первичного ключа, например объект новый и не сохранен |
| `Bitrix\Main\SystemException` | У объекта нет первичного ключа, а у ORM-класса есть связь [`ManyToMany`](../../fields/relations/many-to-many/index.md) или связь `OneToMany` с правилом `FOLLOW` или `SET_NULL` — метод загружает такие связи |
| `Bitrix\Main\DB\SqlQueryException` | База данных отклонила запрос, например запись связана внешним ключом |

## Особенности

- Метод передает себя в [DataManager::setCurrentDeletingObject](../../data/data-manager/set-current-deleting-object.md), поэтому обработчики событий удаления получают значения полей объекта.
- Метод обрабатывает связи по правилу удаления, которое задает `configureCascadeDeletePolicy` поля. Константы правил — в классе `Bitrix\Main\ORM\Fields\Relations\CascadePolicy`:
  - ссылка `Reference` с правилом `CascadePolicy::FOLLOW` удаляет связанный объект,
  - связь `OneToMany` с правилом `CascadePolicy::FOLLOW` загружает коллекцию и удаляет ее объекты,
  - связь `OneToMany` с правилом по умолчанию `CascadePolicy::SET_NULL` загружает коллекцию, записывает `null` в ссылку каждого объекта и сохраняет его,
  - связь `ManyToMany` удаляет записи промежуточной таблицы.
- Для ссылки `Reference` с правилом `CascadePolicy::FOLLOW` связанный объект должен быть загружен в объект. Иначе PHP выбрасывает `Error` с текстом `Call to a member function delete() on null`.
- После вызова метод удаляет из объекта значения первичного ключа и переводит объект в состояние `State::DELETED`, даже если `DataManager::delete` вернул ошибку и запись осталась в базе данных. Проверяйте результат методом `isSuccess`.

## Примеры

**Пример.** Код добавляет запись, удаляет ее через объект и проверяет состояние объекта. Блок `finally` удаляет временную таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Objectify\State;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_measure_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            (new StringField('CODE'))->configureRequired(),
            (new StringField('NAME'))->configureNullable(),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $id = DemoUnitTable::add(['CODE' => 'kg'])->getId();

    $unit = DemoUnitTable::wakeUpObject($id);
    $result = $unit->delete();

    echo var_export($result->isSuccess(), true) . ' '
        . var_export($unit->state === State::DELETED, true) . ' '
        . var_export($unit->getId(), true) . ' '
        . DemoUnitTable::getCount();
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `true true NULL 0`.

## Смотрите также

- [EntityObject::save](save.md)
- [EntityObject::removeAll](remove-all.md)
- [DataManager::delete](../../data/data-manager/delete.md)
