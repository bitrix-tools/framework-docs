---
title: Добавить недавно выбранный элемент EntityUsageTable::merge
description: Метод EntityUsageTable::merge добавляет элемент в недавно выбранные пользователя в одном контексте или обновляет дату выбора, если элемент там уже есть. Метод возвращает true или false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityUsageTable::merge` запоминает, что пользователь выбрал элемент в контексте. Если такой записи нет, метод добавляет ее. Если запись уже есть, метод обновляет в ней дату выбора `LAST_USE_DATE`. Диалог выбора [ui.entity-selector](../../../../../ui/entity-selector/index.md) сохраняет недавние элементы именно так.

Сигнатура метода в классе `Bitrix\Main\UI\EntitySelector\EntityUsageTable`:

```php
public static function merge(array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Задает данные записи. Ключи массива — в таблице ниже |

Ключи массива `data`:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `CONTEXT`\* | `string` | Контекст — место, где пользователь выбрал элемент. Метод записывает контекст в верхнем регистре |
| `ENTITY_ID`\* | `string` | Тип элемента, например `user` или `project`. Метод записывает тип в нижнем регистре |
| `ITEM_ID`\* | `string` или `int` | Идентификатор элемента, например `5` или `5:F` |
| `USER_ID` | `int` | Идентификатор пользователя, который выбрал элемент. Если ключа нет или значение не больше нуля, метод берет текущего пользователя |
| `ITEM_ID_INT` | `int` | Число для поля `ITEM_ID_INT`. Если ключа нет или значение не целое число, метод берет первое число из `ITEM_ID`, а без чисел — `0` |
| `PREFIX` | `string` | Префикс кода получателя. Если ключа нет или значение пустое, метод берет префикс для типа из правил метода [Converter::getCompatEntities](../converter/get-compat-entities.md), а для других типов — пустую строку |

## Возвращаемое значение

Метод возвращает `true`, если выполнил запрос к базе данных. Метод возвращает `false` и ничего не записывает в случаях:

- нет пользователя — ключа `USER_ID` нет или значение не больше нуля, а пользователь не авторизован,
- `CONTEXT` или `ENTITY_ID` пустые или не строки,
- `ITEM_ID` пустой или не строка и не целое число. Метод считает пустыми и идентификаторы `0` и `'0'`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\DB\SqlQueryException` | База данных вернула ошибку на запрос записи |

## Особенности

- Метод записывает данные одним SQL-запросом, а не методами `add` или `update`. Он не вызывает события ORM, не проверяет поля, не очищает кеш ORM-класса и не проверяет, есть ли пользователь и выбранный элемент.
- Метод не ограничивает число записей в контексте. Как ядро удаляет старые записи — в разделе [Как ядро очищает таблицу](index.md#cleanup).
- Поле контекста в базе данных вмещает 50 символов. MySQL без строгого режима обрезает более длинный контекст и записывает начало строки. В строгом режиме MySQL и в PostgreSQL запрос завершается ошибкой, и метод выбрасывает исключение `SqlQueryException`. Выбирайте контекст не длиннее 50 символов.
- Если не передать `PREFIX`, у отделов префикс зависит от идентификатора. Идентификатор `5:F` получает префикс `D`, а `5` — `DR`.

## Примеры

**Пример.** Код записывает элемент дважды, проверяет, что запись одна, а дата выбора обновилась, и пробует записать элемент без контекста. Блок `finally` удаляет записи контекста `demo_api_context`:

```php
<?php
use Bitrix\Main\UI\EntitySelector\EntityUsageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = [
    '=USER_ID' => 1,
    '=CONTEXT' => 'DEMO_API_CONTEXT',
];
$data = [
    'USER_ID' => 1,
    'CONTEXT' => 'demo_api_context',
    'ENTITY_ID' => 'Project',
    'ITEM_ID' => 3,
];

try
{
    var_dump(EntityUsageTable::merge($data));
    $firstDate = EntityUsageTable::getRow(['filter' => $filter])['LAST_USE_DATE'];

    sleep(1);
    EntityUsageTable::merge($data);
    $row = EntityUsageTable::getRow([
        'select' => ['ENTITY_ID', 'ITEM_ID', 'PREFIX', 'CONTEXT', 'LAST_USE_DATE'],
        'filter' => $filter,
    ]);

    echo EntityUsageTable::getCount($filter) . ' '
        . $row['ENTITY_ID'] . ' ' . $row['ITEM_ID'] . ' ' . $row['PREFIX'] . ' ' . $row['CONTEXT'] . ' '
        . var_export($row['LAST_USE_DATE']->getTimestamp() > $firstDate->getTimestamp(), true) . PHP_EOL;

    var_dump(EntityUsageTable::merge(['ENTITY_ID' => 'user', 'ITEM_ID' => 1, 'USER_ID' => 1]));
}
finally
{
    EntityUsageTable::deleteByFilter($filter);
}
```

Код выведет:

```text
bool(true)
1 project 3 SG DEMO_API_CONTEXT true
bool(false)
```

Метод записал тип в нижнем регистре, контекст — в верхнем, а префикс `SG` взял из правил для типа `project`. Без контекста метод вернул `false`.

## Смотрите также

- [EntityUsageTable](index.md)
- [Converter::getCompatEntities](../converter/get-compat-entities.md)
- [FinderDestTable](../../../finder-dest-table/index.md)
