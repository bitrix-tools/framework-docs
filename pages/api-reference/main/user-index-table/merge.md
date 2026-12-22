---
title: Записать индекс пользователя одним запросом UserIndexTable::merge
description: Метод UserIndexTable::merge добавляет запись поискового индекса пользователя или обновляет запись с тем же USER_ID одним запросом, без событий и проверок ORM.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserIndexTable::merge` добавляет запись поискового индекса пользователя. Если запись с таким `USER_ID` уже есть, метод обновляет ее. Метод выполняет обе операции одним запросом. В MySQL метод строит запрос `INSERT … ON DUPLICATE KEY UPDATE`, в PostgreSQL — `INSERT … ON CONFLICT … DO UPDATE`.

Метод [UserTable::indexRecord](../user-table/index-record.md) вызывает `merge` сам и передает все поля индекса вместе с готовыми поисковыми строками. Чтобы обновить индекс пользователя, вызывайте `UserTable::indexRecord`, а не этот метод.

Сигнатура метода в классе `Bitrix\Main\UserIndexTable`:

```php
public static function merge(array $data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Задает поля записи — массив вида `['USER_ID' => 5, 'WORK_POSITION' => 'Manager']`. Ключи — имена полей из раздела [Поля](index.md#fields). Ключ `USER_ID` нужен, чтобы найти запись, но метод не проверяет, что его передали. Кроме него передайте хотя бы один ключ. Если других ключей нет, метод вернет ошибку |

## Возвращаемое значение

Метод возвращает объект [AddResult](../orm/data/add-result/index.md).

Если база данных выполнила запрос, метод [getData](../result/get-data.md) возвращает массив `data`. Метод [getId](../orm/data/add-result/get-id.md) не возвращает идентификатор записи: у таблицы нет автоинкрементного поля. В MySQL метод `getId` возвращает `0`, в PostgreSQL — последнее значение последовательности в соединении, которое к записи не относится. Идентификатор пользователя берите из `data`.

Если в `data` нет полей для обновления, метод не выполняет запрос. Результат содержит ошибку с текстом `Error constructing query`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\DB\SqlQueryException` | База данных не выполнила запрос |

## Особенности

- Метод пишет в таблицу в обход ORM. Он не отправляет события, не проверяет значения валидаторами и не очищает кеш выборок класса.
- Метод пропускает ключи, для которых в таблице нет колонки, и для каждого такого ключа выдает предупреждение `E_USER_WARNING`.
- Для полей `SEARCH_USER_CONTENT`, `SEARCH_ADMIN_CONTENT` и `SEARCH_DEPARTMENT_CONTENT` запрос обновления сравнивает хеши SHA-1 старого и нового значения. Если они совпадают, база данных оставляет старое значение. Так метод не перезаписывает поисковую строку, которая не изменилась.
- Метод экранирует значения сам, поэтому передавайте их как есть.

## Примеры

**Пример.** Для примера код создает внутри транзакции временного пользователя. Метод `CUser::Add` сам записывает индекс. Затем код меняет должность в индексе и вызывает `merge` без полей для обновления. В конце код откатывает транзакцию, и пользователь вместе с индексом пропадает:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Security\Random;
use Bitrix\Main\UserIndexTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTransaction();

try
{
    $suffix = Random::getString(8);
    $password = Random::getString(12, true) . 'aA1!';

    $user = new CUser();
    $userId = (int)$user->Add([
        'LOGIN' => 'demo_api_' . $suffix,
        'EMAIL' => 'demo_api_' . $suffix . '@example.ru',
        'PASSWORD' => $password,
        'CONFIRM_PASSWORD' => $password,
    ]);

    if ($userId <= 0)
    {
        echo $user->LAST_ERROR;
        return;
    }

    $result = UserIndexTable::merge([
        'USER_ID' => $userId,
        'WORK_POSITION' => 'Manager',
    ]);

    echo var_export($result->isSuccess(), true) . ' ';
    echo UserIndexTable::getRowById($userId)['WORK_POSITION'] . PHP_EOL;

    $result = UserIndexTable::merge(['USER_ID' => $userId]);

    echo var_export($result->isSuccess(), true) . ' ' . implode(', ', $result->getErrorMessages());
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет:

```text
true Manager
false Error constructing query
```

Первый вызов обновил запись, которую создал `CUser::Add`. Во втором вызове нет полей для обновления, поэтому метод вернул ошибку.

## Смотрите также

- [UserTable::indexRecord](../user-table/index-record.md)
- [UserTable::deleteIndexRecord](../user-table/delete-index-record.md)
- [SqlHelper::prepareMerge](../db/sql-helper/prepare-merge.md)
