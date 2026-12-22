---
title: Перенести последних получателей из настроек пользователей FinderDestTable::migrateData
description: Метод FinderDestTable::migrateData переносит последних выбранных получателей из настроек пользователей старого формата в таблицу FinderDestTable.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FinderDestTable::migrateData` переносит последних выбранных получателей из настроек пользователей в таблицу класса. Источник — настройки пользователей `CUserOptions` категорий `socialnetwork` и `crm`. Метод рассчитан на однократный перенос. Модули его не вызывают.

Сигнатура метода в классе `Bitrix\Main\FinderDestTable`:

```php
public static function migrateData()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод читает настройки всех пользователей с именем `log_destination` в двух категориях и записывает коды получателей методом `merge`:

  | Категория настройки | Что читает метод | Контекст записи |
  | --- | --- | --- |
  | `socialnetwork` | Значение — массив. Метод берет ключи `users`, `sonetgroups`, `department`, `companies`, `contacts`, `leads` и `deals`. Каждое значение — объект JavaScript, коды получателей — его ключи | `BLOG_POST` |
  | `crm` | Значение — массив строк. Каждая строка — коды получателей через запятую | `CRM_POST` |

- В перенос попадают и общие настройки — с идентификатором пользователя `0`. Для них метод `merge` берет текущего пользователя и записывает получателей ему. Без авторизованного пользователя метод `merge` не записывает таких получателей.
- При записи метод `merge` ставит в поле `LAST_USE_DATE` текущую дату, а не дату, когда пользователь выбирал получателя. Если запись уже есть, метод обновляет в ней дату.
- Метод не удаляет настройки пользователей после переноса. Повторный вызов снова записывает тех же получателей и обновляет даты.
- За один вызов метод обходит настройки всех пользователей. На сайте с большим числом пользователей вызов занимает время.

## Примеры

**Пример.** Код сохраняет пользователю с идентификатором `1` настройку старого формата с группой `SG999001`, вызывает перенос и читает запись группы. Код работает в транзакции и откатывает ее в блоке `finally`, поэтому настройки пользователей и таблица после примера не меняются:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\FinderDestTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTransaction();

try
{
    CUserOptions::SetOption(
        'socialnetwork',
        'log_destination',
        ['sonetgroups' => "{'SG999001':'sonetgroups'}"],
        false,
        1
    );

    FinderDestTable::migrateData();

    $row = FinderDestTable::getRow([
        'select' => ['CONTEXT', 'ENTITY_ID', 'ITEM_ID'],
        'filter' => [
            '=USER_ID' => 1,
            '=ENTITY_ID' => 'project',
            '=ITEM_ID' => '999001',
        ],
    ]);

    echo $row['CONTEXT'] . ' ' . $row['ENTITY_ID'] . ' ' . $row['ITEM_ID'];
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `BLOG_POST project 999001`.

## Смотрите также

- [FinderDestTable](index.md)
- [FinderDestTable::convertRights](convert-rights.md)
