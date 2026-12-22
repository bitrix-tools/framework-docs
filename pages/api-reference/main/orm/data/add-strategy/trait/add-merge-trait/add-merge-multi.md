---
title: Добавить или изменить несколько записей AddMergeTrait::addMergeMulti
description: Метод addMergeMulti из трейта AddMergeTrait добавляет несколько записей ORM одним запросом и изменяет записи с ключом, который уже есть в таблице. Набор полей у всех записей должен совпадать.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `addMergeMulti` добавляет в таблицу ORM-класса несколько записей. Если запись с таким уникальным ключом уже есть, метод записывает в нее новые значения. Метод есть у класса, который подключил трейт [AddMergeTrait](index.md).

Метод работает так же, как [DataManager::addMulti](../../../data-manager/add-multi.md). Он сначала проверяет все записи и только потом пишет их в таблицу. Если хотя бы одна запись не прошла проверку, метод не добавляет и не изменяет ни одной. Метод строит запрос к базе данных через стратегию `Merge`.

Сигнатура метода в трейте `Bitrix\Main\ORM\Data\AddStrategy\Trait\AddMergeTrait`:

```php
final public static function addMergeMulti(array $rows, $ignoreEvents = false): AddResult
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rows\* | `array` | Задает список записей. Каждая запись — массив `имя поля => значение`, как в параметре `data` метода [addMerge](add-merge.md). Набор полей у всех записей должен совпадать |
| ignoreEvents | `bool` | Задает, отключить ли события ORM. Если параметр равен `true`, метод не отправляет события. По умолчанию — `false` |

Сигнатура не объявляет тип параметра `ignoreEvents`.

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\ORM\Data\AddResult](../../../add-result/index.md). Для двух и больше записей метод [getId](../../../add-result/get-id.md) результата возвращает `null`, потому что метод `addMergeMulti` не собирает идентификаторы записей.

Результат не сообщает, сколько записей метод добавил и сколько изменил. Метод `isSuccess` возвращает `true`, если все записи прошли проверку.

Если массив `rows` пустой, результат содержит ошибку `There is no data to add.`. Для одной записи метод работает как [addMerge](add-merge.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotSupportedException` | Стратегия `Merge` получила набор полей ключа, который она не поддерживает. Подробнее — в разделе [Уникальный ключ](index.md#unique-key) |
| `Bitrix\Main\DB\SqlQueryException` | Таблицы нет или база данных отклонила запрос. Например, в одном запросе у записей разное число полей или в записях нет полей, кроме полей ключа |

## Особенности

- Если метод сохраняет записи одним запросом, он берет список колонок запроса и колонок для изменения из первой записи. Метод сортирует поля каждой записи по имени и подставляет значения в эти колонки по позиции, а не по имени. Если число полей совпадает, а имена разные, метод не выбрасывает исключение и записывает значения в колонки других полей. Например, для записей `['CODE' => 'e', 'NAME' => 'n']` и `['CODE' => 'f', 'NOTE' => 'x']` значение `x` попадет в колонку `NAME`.
- Если в записях нет полей, кроме полей ключа, метод перед таким запросом вызывает `trigger_error` с уровнем `E_USER_WARNING`.
- Если `ignoreEvents` равен `false`, метод отправляет события добавления для каждой записи, хотя комментарий к методу в коде ядра говорит обратное. События изменения не срабатывают.
- Если код не отключил события и у ORM-класса есть поле с автоинкрементом, метод выполняет отдельный запрос для каждой записи и вызывает `trigger_error` с уровнем `E_USER_NOTICE`. В остальных случаях метод сохраняет все записи одним запросом.
- Метод заполняет поля со значением по умолчанию, которых нет в записи, и записывает их поверх прежних значений, как метод [addMerge](add-merge.md).

## Примеры

**Пример.** Таблица хранит название единицы измерения на каждом языке. Код добавляет английское название, затем сохраняет списком новое английское и немецкое названия. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\AddStrategy\Trait\AddMergeTrait;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitNameTable extends DataManager
{
    use AddMergeTrait;

    public static function getTableName()
    {
        return 'demo_api_unit_names';
    }

    public static function getMap()
    {
        return [
            (new StringField('CODE'))->configurePrimary(),
            (new StringField('LANGUAGE_ID'))->configurePrimary(),
            new StringField('NAME'),
        ];
    }
}

DemoUnitNameTable::getEntity()->createDbTable();

try
{
    DemoUnitNameTable::addMerge(['CODE' => 'kg', 'LANGUAGE_ID' => 'en', 'NAME' => 'Kilo']);

    DemoUnitNameTable::addMergeMulti(
        [
            ['CODE' => 'kg', 'LANGUAGE_ID' => 'en', 'NAME' => 'Kilogram'],
            ['CODE' => 'kg', 'LANGUAGE_ID' => 'de', 'NAME' => 'Kilogramm'],
        ],
        true
    );

    $rows = DemoUnitNameTable::getList(['order' => ['LANGUAGE_ID' => 'ASC']])->fetchAll();
    foreach ($rows as $row)
    {
        echo $row['LANGUAGE_ID'] . ': ' . $row['NAME'] . "\n";
    }
}
finally
{
    Application::getConnection()->dropTable(DemoUnitNameTable::getTableName());
}
```

Код выведет:

```text
de: Kilogramm
en: Kilogram
```

Один запрос добавил немецкое название и заменил английское.

## Смотрите также

- [AddMergeTrait::addMerge](add-merge.md)
- [AddInsertIgnoreTrait::addInsertIgnoreMulti](../add-insert-ignore-trait/add-insert-ignore-multi.md)
- [DataManager::addMulti](../../../data-manager/add-multi.md)
