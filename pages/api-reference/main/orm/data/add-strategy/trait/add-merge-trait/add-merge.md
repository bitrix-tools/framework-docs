---
title: Добавить или изменить запись AddMergeTrait::addMerge
description: Метод addMerge из трейта AddMergeTrait добавляет запись ORM, а если запись с таким ключом уже есть — записывает в нее новые значения. Метод отправляет события добавления и проверяет поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `addMerge` добавляет запись в таблицу ORM-класса. Если запись с таким уникальным ключом уже есть, метод записывает в нее значения из `data`. Метод есть у класса, который подключил трейт [AddMergeTrait](index.md).

Метод работает так же, как [DataManager::add](../../../data-manager/add.md). Он заполняет значения по умолчанию, отправляет события, проверяет поля и сохраняет пользовательские поля. Отличается запрос к базе данных. В MySQL стратегия `Merge` строит запрос `INSERT ... ON DUPLICATE KEY UPDATE`, в PostgreSQL — `INSERT ... ON CONFLICT (поля ключа) DO UPDATE`.

Сигнатура метода в трейте `Bitrix\Main\ORM\Data\AddStrategy\Trait\AddMergeTrait`:

```php
final public static function addMerge(array $data): AddResult
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Задает значения полей `имя поля => значение`. Другой формат — массив с ключами `fields` и `auth_context`, как у [DataManager::add](../../../data-manager/add.md). Кроме полей ключа в записи должно быть хотя бы одно другое поле |

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\ORM\Data\AddResult](../../../add-result/index.md). Метод [getId](../../../add-result/get-id.md) результата возвращает:

- значение автоинкремента новой записи,
- значение автоинкремента измененной записи, если поля уникального ключа не содержат автоинкремента,
- значение первичного ключа из `data`, если у ORM-класса нет поля с автоинкрементом.

Подробнее об уникальном ключе — в разделе [Уникальный ключ](index.md#unique-key).

Результат не сообщает, добавил метод запись или изменил. Метод `isSuccess` возвращает `true` в обоих случаях, если поля прошли проверку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotSupportedException` | Стратегия `Merge` получила набор полей ключа, который она не поддерживает. Подробнее — в разделе [Уникальный ключ](index.md#unique-key) |
| `ValueError` | В MySQL в записи нет полей, кроме полей ключа, и значения по умолчанию их не добавили. Метод передает драйверу пустой запрос |
| `Bitrix\Main\DB\SqlQueryException` | Таблицы нет или база данных отклонила запрос |

## Особенности

- Метод отправляет события добавления `OnBeforeAdd`, `OnAdd` и `OnAfterAdd`, хотя комментарий к методу в коде ядра говорит обратное. Когда метод изменяет существующую запись, тоже срабатывают события добавления. События изменения `OnBeforeUpdate`, `OnUpdate` и `OnAfterUpdate` не срабатывают.
- Метод записывает в существующую запись все переданные поля, кроме полей ключа. Поля, которых нет в `data`, сохраняют прежние значения. Исключение — поля со значением по умолчанию. Метод заполняет их, как при добавлении, и записывает значение по умолчанию поверх прежнего.
- Поле, которое проверка требует при добавлении, например поле с `configureRequired`, передавайте и при изменении записи.
- В MySQL запрос изменяет запись, если совпал любой уникальный индекс таблицы, а не только поля ключа ORM-класса. Если код не передал в `data` поля ключа ORM-класса, метод `getId` может вернуть идентификатор другой записи. Метод `addMerge` ищет запись по полям ключа из `data`, а без этих полей берет первую строку таблицы.
- Если запрос не изменил таблицу, метод не очищает кеш выборок ORM-класса.

## Примеры

**Пример.** У временной таблицы первичный ключ — строковое поле `CODE`. У поля `STATUS` есть значение по умолчанию. Обработчики записывают, какие события сработали. Код дважды сохраняет единицу измерения с кодом `kg`. Первый раз код передает статус, второй раз — другое название без статуса. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\AddStrategy\Trait\AddMergeTrait;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\EventManager;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    use AddMergeTrait;

    public static function getTableName()
    {
        return 'demo_api_units';
    }

    public static function getMap()
    {
        return [
            (new StringField('CODE'))->configurePrimary(),
            new StringField('NAME'),
            (new StringField('STATUS'))->configureDefaultValue('new'),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $events = [];
    foreach ([DataManager::EVENT_ON_AFTER_ADD, DataManager::EVENT_ON_AFTER_UPDATE] as $type)
    {
        EventManager::getInstance()->addEventHandler(
            DemoUnitTable::class,
            $type,
            function () use (&$events, $type)
            {
                $events[] = $type;
            }
        );
    }

    DemoUnitTable::addMerge(['CODE' => 'kg', 'NAME' => 'Kilo', 'STATUS' => 'checked']);
    $result = DemoUnitTable::addMerge(['CODE' => 'kg', 'NAME' => 'Kilogram']);

    $row = DemoUnitTable::getRowById($result->getId());
    echo 'ID: ' . $result->getId() . "\n";
    echo 'Rows: ' . DemoUnitTable::getCount() . ', name: ' . $row['NAME'] . ', status: ' . $row['STATUS'] . "\n";
    echo 'Events: ' . implode(', ', $events);
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
ID: kg
Rows: 1, name: Kilogram, status: new
Events: OnAfterAdd, OnAfterAdd
```

Второй вызов изменил существующую запись, но сработало событие добавления. Метод заменил статус `checked` значением по умолчанию `new`, потому что второй вызов не передал поле `STATUS`.

## Смотрите также

- [AddMergeTrait::addMergeMulti](add-merge-multi.md)
- [MergeTrait::merge](../../../internal/merge-trait/merge.md)
- [AddInsertIgnoreTrait::addInsertIgnore](../add-insert-ignore-trait/add-insert-ignore.md)
