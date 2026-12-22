---
title: Добавить запись без повтора ключа AddInsertIgnoreTrait::addInsertIgnore
description: Метод addInsertIgnore из трейта AddInsertIgnoreTrait добавляет запись ORM, если записи с таким ключом нет. Если запись уже есть, метод оставляет ее без изменений и не возвращает ошибку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `addInsertIgnore` добавляет запись в таблицу ORM-класса, если записи с таким уникальным ключом нет. Если запись уже есть, метод оставляет ее без изменений и возвращает успешный результат. Метод есть у класса, который подключил трейт [AddInsertIgnoreTrait](index.md).

Метод работает так же, как [DataManager::add](../../../data-manager/add.md). Он заполняет значения по умолчанию, отправляет события, проверяет поля и сохраняет пользовательские поля. Отличается запрос к базе данных. В MySQL стратегия `InsertIgnore` строит запрос `INSERT IGNORE`, в PostgreSQL — `INSERT ... ON CONFLICT DO NOTHING`.

Сигнатура метода в трейте `Bitrix\Main\ORM\Data\AddStrategy\Trait\AddInsertIgnoreTrait`:

```php
final public static function addInsertIgnore(array $data): AddResult
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Задает значения полей `имя поля => значение`. Другой формат — массив с ключами `fields` и `auth_context`, как у [DataManager::add](../../../data-manager/add.md) |

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\ORM\Data\AddResult](../../../add-result/index.md). Метод [getId](../../../add-result/get-id.md) результата возвращает:

- значение автоинкремента новой записи,
- значение автоинкремента найденной записи, если запись уже была, а поля уникального ключа не содержат автоинкремента,
- значение первичного ключа из `data`, если у ORM-класса нет поля с автоинкрементом.

Подробнее об уникальном ключе — в разделе [Уникальный ключ](index.md#unique-key).

Результат не сообщает, добавил метод запись или нет. Метод `isSuccess` возвращает `true` в обоих случаях, если поля прошли проверку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotSupportedException` | Стратегия `InsertIgnore` получила набор полей ключа, который она не поддерживает. Подробнее — в разделе [Уникальный ключ](index.md#unique-key) |
| `Bitrix\Main\DB\SqlQueryException` | Таблицы нет или база данных отклонила запрос |

## Особенности

- Метод отправляет события `OnBeforeAdd`, `OnAdd` и `OnAfterAdd`, хотя комментарий к методу в коде ядра говорит обратное. Событие `OnAfterAdd` срабатывает, даже если запись уже была и метод ее не добавил.
- Если запрос не изменил таблицу, метод не очищает кеш выборок ORM-класса.
- Запрос не добавляет запись, если совпал любой уникальный индекс таблицы, а не только поля ключа ORM-класса. Так работают и `INSERT IGNORE` в MySQL, и `ON CONFLICT DO NOTHING` в PostgreSQL. Стратегия не указывает в запросе колонки ключа.
- Если запрос не добавил запись из-за другого уникального индекса, а код не передал в `data` поля ключа ORM-класса, метод `getId` может вернуть идентификатор другой записи. Метод `addInsertIgnore` ищет существующую запись по полям ключа из `data`, а без этих полей берет первую строку таблицы. Например, у таблицы автоинкремент `ID` и уникальный индекс по `CODE`. Если повторить `CODE` записи с `ID`, равным `2`, метод `getId` вернет `1`.

## Примеры

**Пример.** У временной таблицы первичный ключ — строковое поле `CODE`. Обработчик считает события `OnAfterAdd`. Код дважды добавляет запись с кодом `kg` и разными названиями. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\AddStrategy\Trait\AddInsertIgnoreTrait;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\EventManager;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    use AddInsertIgnoreTrait;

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

$connection = Application::getConnection();
DemoUnitTable::getEntity()->createDbTable();

try
{
    $events = 0;
    EventManager::getInstance()->addEventHandler(
        DemoUnitTable::class,
        DataManager::EVENT_ON_AFTER_ADD,
        function () use (&$events)
        {
            $events++;
        }
    );

    foreach (['Kilo', 'Kilogram'] as $name)
    {
        $result = DemoUnitTable::addInsertIgnore(['CODE' => 'kg', 'NAME' => $name]);
        echo 'ID: ' . $result->getId() . "\n";
    }

    $rows = DemoUnitTable::getList()->fetchAll();
    echo 'Rows: ' . count($rows) . ', name: ' . $rows[0]['NAME'] . ', events: ' . $events;
}
finally
{
    $connection->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
ID: kg
ID: kg
Rows: 1, name: Kilo, events: 2
```

Второй вызов не изменил запись и вернул ключ из `data`. Событие `OnAfterAdd` сработало оба раза.

## Смотрите также

- [AddInsertIgnoreTrait::addInsertIgnoreMulti](add-insert-ignore-multi.md)
- [AddMergeTrait::addMerge](../add-merge-trait/add-merge.md)
- [DataManager::add](../../../data-manager/add.md)
