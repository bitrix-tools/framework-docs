---
title: Добавить несколько записей без повтора ключа AddInsertIgnoreTrait::addInsertIgnoreMulti
description: Метод addInsertIgnoreMulti из трейта AddInsertIgnoreTrait добавляет несколько записей ORM. Метод не добавляет записи с ключом, который уже есть в таблице, и не возвращает ошибку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `addInsertIgnoreMulti` добавляет в таблицу ORM-класса несколько записей. Если запись с таким уникальным ключом уже есть в таблице, метод не добавляет новую запись и не меняет существующую. Метод есть у класса, который подключил трейт [AddInsertIgnoreTrait](index.md).

Метод работает так же, как [DataManager::addMulti](../../../data-manager/add-multi.md). Он сначала проверяет все записи и только потом пишет их в таблицу. Если хотя бы одна запись не прошла проверку, метод не добавляет ни одной. Отличается запрос к базе данных. В MySQL стратегия `InsertIgnore` строит запрос `INSERT IGNORE`, в PostgreSQL — `INSERT ... ON CONFLICT DO NOTHING`.

Сигнатура метода в трейте `Bitrix\Main\ORM\Data\AddStrategy\Trait\AddInsertIgnoreTrait`:

```php
final public static function addInsertIgnoreMulti(array $rows, bool $ignoreEvents = false): AddResult
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rows\* | `array` | Задает список записей. Каждая запись — массив `имя поля => значение`, как в параметре `data` метода [addInsertIgnore](add-insert-ignore.md). Набор полей у записей может различаться |
| ignoreEvents | `bool` | Задает, отключить ли события ORM. Если параметр равен `true`, метод не отправляет события. По умолчанию — `false` |

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\ORM\Data\AddResult](../../../add-result/index.md). Для двух и больше записей метод [getId](../../../add-result/get-id.md) результата возвращает `null`, потому что метод `addInsertIgnoreMulti` не собирает идентификаторы новых записей.

Результат не сообщает, сколько записей метод добавил. Метод `isSuccess` возвращает `true`, если все записи прошли проверку.

Если массив `rows` пустой, результат содержит ошибку `There is no data to add.`. Для одной записи метод работает как [addInsertIgnore](add-insert-ignore.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotSupportedException` | Стратегия `InsertIgnore` получила набор полей ключа, который она не поддерживает. Подробнее — в разделе [Уникальный ключ](index.md#unique-key) |
| `Bitrix\Main\DB\SqlQueryException` | Таблицы нет или база данных отклонила запрос |

## Особенности

- Если `ignoreEvents` равен `false`, метод отправляет события для каждой записи, хотя комментарий к методу в коде ядра говорит обратное. Событие `OnAfterAdd` срабатывает и для записей, которые метод не добавил.
- Если код не отключил события и у ORM-класса есть поле с автоинкрементом, метод выполняет отдельный запрос для каждой записи и вызывает `trigger_error` с уровнем `E_USER_NOTICE`. В остальных случаях метод добавляет все записи одним запросом.
- Если метод добавляет записи одним запросом, для поля, которого нет в записи, он подставляет `DEFAULT` — значение колонки по умолчанию.

## Примеры

**Пример.** Таблица связей хранит пары «пользователь — группа». Код добавляет пару, затем добавляет списком три пары, одна из которых уже есть. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\AddStrategy\Trait\AddInsertIgnoreTrait;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\IntegerField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUserGroupTable extends DataManager
{
    use AddInsertIgnoreTrait;

    public static function getTableName()
    {
        return 'demo_api_user_groups';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('USER_ID'))->configurePrimary(),
            (new IntegerField('GROUP_ID'))->configurePrimary(),
        ];
    }
}

DemoUserGroupTable::getEntity()->createDbTable();

try
{
    DemoUserGroupTable::addInsertIgnore(['USER_ID' => 1, 'GROUP_ID' => 2]);

    $result = DemoUserGroupTable::addInsertIgnoreMulti(
        [
            ['USER_ID' => 1, 'GROUP_ID' => 2],
            ['USER_ID' => 1, 'GROUP_ID' => 3],
            ['USER_ID' => 4, 'GROUP_ID' => 2],
        ],
        true
    );

    var_dump($result->isSuccess(), $result->getId());
    echo 'Rows: ' . DemoUserGroupTable::getCount();
}
finally
{
    Application::getConnection()->dropTable(DemoUserGroupTable::getTableName());
}
```

Код выведет:

```text
bool(true)
NULL
Rows: 3
```

Метод не добавил повторную пару, а две новые пары добавил одним запросом.

## Смотрите также

- [AddInsertIgnoreTrait::addInsertIgnore](add-insert-ignore.md)
- [AddMergeTrait::addMergeMulti](../add-merge-trait/add-merge-multi.md)
- [DataManager::addMulti](../../../data-manager/add-multi.md)
