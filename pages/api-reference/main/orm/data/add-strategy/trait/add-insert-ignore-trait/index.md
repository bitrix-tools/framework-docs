---
title: AddInsertIgnoreTrait — добавление записи ORM без повтора ключа
description: 'Трейт Bitrix\Main\ORM\Data\AddStrategy\Trait\AddInsertIgnoreTrait добавляет ORM-классу методы addInsertIgnore и addInsertIgnoreMulti. Методы не добавляют запись, если запись с таким ключом уже есть, и не возвращают ошибку.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Data\AddStrategy\Trait`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Трейт `AddInsertIgnoreTrait` подключают в наследника [DataManager](../../../data-manager/index.md), чтобы добавлять записи без проверки, есть ли такая запись в таблице. Если записи с таким ключом нет, методы трейта добавляют ее. Если запись уже есть, методы оставляют ее без изменений и не возвращают ошибку. В MySQL методы строят запрос `INSERT IGNORE`, в PostgreSQL — `INSERT ... ON CONFLICT DO NOTHING`.

Трейт подходит для таблиц связей и отметок, где повторная запись ничего не меняет. В модуле `main` класс `Bitrix\Main\UserGroupTable` подключает этот трейт. Класс хранит привязки пользователей к группам.

Методы трейта работают так же, как [DataManager::add](../../../data-manager/add.md) и [DataManager::addMulti](../../../data-manager/add-multi.md). Они отправляют события ORM, проверяют поля и сохраняют пользовательские поля. Отличается только запрос к базе данных. Методы строят его через стратегию `InsertIgnore` интерфейса [AddStrategy](../../contract/add-strategy/index.md). Обычный метод `add` у ORM-класса остается прежним.

Если запись уже есть, но ее нужно изменить, подключите трейт [AddMergeTrait](../add-merge-trait/index.md).

## Методы трейта

| Метод | Описание | С версии |
| --- | --- | --- |
| [addInsertIgnore](add-insert-ignore.md) | Добавляет запись, если записи с таким ключом нет | |
| [addInsertIgnoreMulti](add-insert-ignore-multi.md) | Добавляет несколько записей, кроме записей с ключом, который уже есть | |

Оба метода финальные (`final`) — переопределить их в ORM-классе нельзя.

## Уникальный ключ {#unique-key}

Методы сравнивают записи по первичному ключу ORM-класса. Трейт получает стратегию из защищенного статического метода `getInsertIgnoreStrategy`. Этот метод объявляет служебный трейт `Bitrix\Main\ORM\Data\AddStrategy\Internal\BaseInsertIgnoreTrait`. Метод возвращает стратегию `Bitrix\Main\ORM\Data\AddStrategy\InsertIgnore` по первичному ключу. Некоторые ORM-классы модулей ядра переопределяют этот метод и передают стратегии другие поля ключа.

{% note warning "" %}

Трейт `BaseInsertIgnoreTrait` и метод `getInsertIgnoreStrategy` служебные — в коде ядра у них стоит тег `@internal`. Их поведение может измениться без предупреждения, поэтому не опирайтесь на них в своем коде.

{% endnote %}

Какие наборы полей поддерживает стратегия — в разделе [Реализации](../../contract/add-strategy/index.md#implementations) интерфейса `AddStrategy`. Если стратегия получила неподходящий набор полей, методы трейта выбрасывают `Bitrix\Main\NotSupportedException` при первом вызове. Стратегия не создает уникальный индекс по полям ключа — он должен быть в таблице.

Трейт создает стратегию при первом вызове метода и до конца запроса берет ее из памяти.

Чтобы так же работал и обычный метод `add`, подключите трейт `Bitrix\Main\ORM\Data\AddStrategy\Trait\InsertIgnoreByDefaultTrait` вместо `AddInsertIgnoreTrait`. Трейт `InsertIgnoreByDefaultTrait` меняет стратегию метода `add` и не добавляет новых методов.

## Примеры

**Пример.** Таблица связей хранит пары «пользователь — группа». Первичный ключ таблицы составной. Код дважды добавляет одну пару и один раз другую. Блок `finally` удаляет таблицу:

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
    foreach ([[1, 2], [1, 2], [1, 3]] as [$userId, $groupId])
    {
        $result = DemoUserGroupTable::addInsertIgnore(['USER_ID' => $userId, 'GROUP_ID' => $groupId]);
        echo ($result->isSuccess() ? 'ok' : 'error') . "\n";
    }

    echo 'Rows: ' . DemoUserGroupTable::getCount();
}
finally
{
    Application::getConnection()->dropTable(DemoUserGroupTable::getTableName());
}
```

Код выведет:

```text
ok
ok
ok
Rows: 2
```

Повторная пара не попала в таблицу, а метод не вернул ошибку.

## Смотрите также

- [AddMergeTrait](../add-merge-trait/index.md)
- [AddStrategy](../../contract/add-strategy/index.md)
- [DataManager::add](../../../data-manager/add.md)
