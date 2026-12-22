---
title: UserIndexTable — ORM-класс поискового индекса пользователей
description: Класс Bitrix\Main\UserIndexTable хранит поисковый индекс пользователей — имя, должность, подразделение и поисковые строки, по которым ядро и модули ищут пользователей.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UserIndexTable` — ORM-класс поискового индекса пользователей. Одна запись — индекс одного пользователя: копии имени, должности и названия подразделения и три поисковые строки для полнотекстового поиска.

Метод [UserTable::indexRecord](../user-table/index-record.md) строит индекс. Методы `CUser::Add` и `CUser::Update` вызывают его сами, второй — только если изменились поля из [UserTable::getIndexedFields](../user-table/get-indexed-fields.md). Метод [UserTable::shouldReindex](../user-table/should-reindex.md) проверяет, изменились ли такие поля. При удалении пользователя `CUser::Delete` вызывает метод [UserTable::deleteIndexRecord](../user-table/delete-index-record.md), который удаляет запись индекса.

Класс [UserTable](../user-table/index.md) связан с индексом полем `INDEX`, соединение `INNER JOIN`. Поэтому модули ищут пользователей фильтром `UserTable::getList` по полям связи, например `*INDEX.SEARCH_USER_CONTENT` для полнотекстового поиска или `%=INDEX.LAST_NAME` для поиска по началу фамилии. Метод `Bitrix\Main\UserUtils::getUserSearchFilter` возвращает готовый фильтр по строке поиска.

Метод [merge](merge.md) записывает индекс одним запросом. Вызывайте вместо него `UserTable::indexRecord`. Метод `indexRecord` сам собирает поисковые строки из полей пользователя.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [merge](merge.md) | Добавляет запись индекса или обновляет запись с тем же `USER_ID` одним запросом | |

Защищенный метод `getMergeFields` возвращает поля, по которым `merge` находит существующую запись, — `['USER_ID']`.

## Поля {#fields}

| Поле | Тип | Описание |
| --- | --- | --- |
| `USER_ID` | `IntegerField` | Идентификатор пользователя. Первичный ключ |
| `SEARCH_USER_CONTENT` | `TextField` | Поисковая строка для поиска пользователей — идентификатор, имя, фамилия и должность |
| `SEARCH_ADMIN_CONTENT` | `TextField` | Поисковая строка для поиска в административном разделе. Кроме данных `SEARCH_USER_CONTENT` содержит логин, адрес электронной почты, телефоны, адреса, названия подразделений, значения пользовательских полей и теги пользователя |
| `SEARCH_DEPARTMENT_CONTENT` | `TextField` | Поисковая строка с названиями подразделений пользователя |
| `NAME` | `StringField` | Имя пользователя |
| `SECOND_NAME` | `StringField` | Отчество пользователя |
| `LAST_NAME` | `StringField` | Фамилия пользователя |
| `WORK_POSITION` | `StringField` | Должность пользователя |
| `UF_DEPARTMENT_NAME` | `StringField` | Название первого подразделения пользователя. Метод `UserTable::indexRecord` заполняет поле, если установлены модули `intranet` и `humanresources` |

Класс [MapBuilder](../search/map-builder/index.md) строит поисковые строки. Метод [Content::prepareStringToken](../search/content/prepare-string-token.md) кодирует слова в строках, поэтому значения для поиска по ним готовьте тем же методом.

Карта полей не отмечает поля обязательными и не объявляет связей. Класс `UserTable` объявляет обратную связь — поле `INDEX`.

**Пример.** Для примера код создает внутри транзакции временного пользователя с именем, фамилией и должностью. Метод `CUser::Add` сам записывает индекс. Затем код читает копии полей из индекса. В конце код откатывает транзакцию, и пользователь вместе с индексом пропадает:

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
        'NAME' => 'Demo',
        'LAST_NAME' => 'Example',
        'WORK_POSITION' => 'Manager',
        'PASSWORD' => $password,
        'CONFIRM_PASSWORD' => $password,
    ]);

    if ($userId <= 0)
    {
        echo $user->LAST_ERROR;
        return;
    }

    $index = UserIndexTable::getRow([
        'select' => ['NAME', 'LAST_NAME', 'WORK_POSITION'],
        'filter' => ['=USER_ID' => $userId],
    ]);

    echo implode(' ', $index);
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `Demo Example Manager`.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md).

### Унаследованные методы {#inherited-methods}

Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [UserTable::indexRecord](../user-table/index-record.md)
- [UserTable::deleteIndexRecord](../user-table/delete-index-record.md)
- [UserTable::getIndexedFields](../user-table/get-indexed-fields.md)
- [UserTable::shouldReindex](../user-table/should-reindex.md)
- [MapBuilder](../search/map-builder/index.md)
