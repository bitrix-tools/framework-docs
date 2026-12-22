---
title: AddMergeTrait — добавление или изменение записи ORM с событиями и проверкой полей
description: 'Трейт Bitrix\Main\ORM\Data\AddStrategy\Trait\AddMergeTrait добавляет ORM-классу методы addMerge и addMergeMulti. Методы добавляют запись, а если запись с таким ключом уже есть — изменяют ее. Методы отправляют события и проверяют поля, как DataManager::add.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Data\AddStrategy\Trait`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Трейт `AddMergeTrait` подключают в наследника [DataManager](../../../data-manager/index.md), чтобы сохранять запись без предварительной выборки. Если записи с таким ключом нет, методы трейта добавляют ее. Если запись уже есть, методы записывают в нее новые значения. В MySQL методы строят запрос `INSERT ... ON DUPLICATE KEY UPDATE`, в PostgreSQL — `INSERT ... ON CONFLICT (поля ключа) DO UPDATE`.

Трейт подходит для таблиц, где на каждый ключ приходится одна запись, например для переводов названий по языкам или состояния объекта. Так класс `Bitrix\AI\Model\RoleTranslateNameTable` модуля `ai` хранит названия ролей на разных языках.

Методы трейта работают так же, как [DataManager::add](../../../data-manager/add.md) и [DataManager::addMulti](../../../data-manager/add-multi.md). Они отправляют события добавления, проверяют поля и сохраняют пользовательские поля. Отличается только запрос к базе данных. Методы строят его через стратегию `Merge` интерфейса [AddStrategy](../../contract/add-strategy/index.md). Обычный метод `add` у ORM-класса остается прежним.

Если существующую запись менять не нужно, подключите трейт [AddInsertIgnoreTrait](../add-insert-ignore-trait/index.md).

### Отличие от MergeTrait {#difference}

Трейт [MergeTrait](../../../internal/merge-trait/index.md) из пространства имен `Bitrix\Main\ORM\Data\Internal` тоже добавляет или изменяет запись одним запросом. Метод `MergeTrait::merge` пишет в таблицу напрямую, а методы `AddMergeTrait` проходят тот же путь, что и метод `DataManager::add`.

| | `AddMergeTrait::addMerge` | `MergeTrait::merge` |
| --- | --- | --- |
| События ORM | Отправляет события добавления | Не отправляет |
| Проверка полей и валидаторы | Выполняет | Не выполняет |
| Значения по умолчанию и пользовательские поля | Заполняет и сохраняет | Не заполняет и не сохраняет |
| Ключи массива | Имена полей ORM | Имена колонок таблицы |
| Значения для изменения | Те же, что для добавления | Отдельный массив. Значение может быть выражением `SqlExpression` |
| Поля уникального ключа | Первичный ключ, подробнее — в разделе [Уникальный ключ](#unique-key) | Код передает поля в вызове. По умолчанию — первичный ключ |
| Результат | Объект `AddResult` с идентификатором записи | Ничего не возвращает |
| Несколько записей одним запросом | Метод [addMergeMulti](add-merge-multi.md) | Нет |

Выбирайте `AddMergeTrait`, если у таблицы есть обработчики событий или обязательные поля. Выбирайте `MergeTrait`, если нужно изменить значение выражением, например увеличить счетчик.

## Методы трейта

| Метод | Описание | С версии |
| --- | --- | --- |
| [addMerge](add-merge.md) | Добавляет запись или изменяет существующую | |
| [addMergeMulti](add-merge-multi.md) | Добавляет несколько записей или изменяет существующие одним запросом | |

Оба метода финальные (`final`) — переопределить их в ORM-классе нельзя.

## Уникальный ключ {#unique-key}

Методы ищут существующую запись по первичному ключу ORM-класса. Трейт получает стратегию из защищенного статического метода `getMergeStrategy`. Этот метод объявляет служебный трейт `Bitrix\Main\ORM\Data\AddStrategy\Internal\BaseMergeTrait`. Метод возвращает стратегию `Bitrix\Main\ORM\Data\AddStrategy\Merge` по первичному ключу. Некоторые ORM-классы модулей ядра, например `Bitrix\AI\Model\RoleTranslateNameTable`, переопределяют этот метод и передают стратегии другие поля ключа.

{% note warning "" %}

Трейт `BaseMergeTrait` и метод `getMergeStrategy` служебные — в коде ядра у них стоит тег `@internal`. Их поведение может измениться без предупреждения, поэтому не опирайтесь на них в своем коде.

{% endnote %}

Какие наборы полей поддерживает стратегия — в разделе [Реализации](../../contract/add-strategy/index.md#implementations) интерфейса `AddStrategy`. Если стратегия получила неподходящий набор полей, методы трейта выбрасывают `Bitrix\Main\NotSupportedException` при первом вызове. Стратегия не создает уникальный индекс по полям ключа — он должен быть в таблице.

Трейт создает стратегию при первом вызове метода и до конца запроса берет ее из памяти.

Чтобы так же работал и обычный метод `add`, подключите трейт `Bitrix\Main\ORM\Data\AddStrategy\Trait\MergeByDefaultTrait` вместо `AddMergeTrait`. Трейт `MergeByDefaultTrait` меняет стратегию метода `add` и не добавляет новых методов.

## Примеры

**Пример.** Таблица хранит название единицы измерения на каждом языке. Первичный ключ таблицы составной. Код дважды сохраняет название для одного языка. Первый вызов добавляет запись, второй заменяет название. Блок `finally` удаляет таблицу:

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
            (new StringField('NAME'))->configureRequired(),
        ];
    }
}

DemoUnitNameTable::getEntity()->createDbTable();

try
{
    foreach (['Kilo', 'Kilogram'] as $name)
    {
        DemoUnitNameTable::addMerge(['CODE' => 'kg', 'LANGUAGE_ID' => 'en', 'NAME' => $name]);
    }

    $rows = DemoUnitNameTable::getList()->fetchAll();
    echo count($rows) . ' ' . $rows[0]['NAME'];
}
finally
{
    Application::getConnection()->dropTable(DemoUnitNameTable::getTableName());
}
```

Код выведет `1 Kilogram`.

## Смотрите также

- [MergeTrait](../../../internal/merge-trait/index.md)
- [AddInsertIgnoreTrait](../add-insert-ignore-trait/index.md)
- [AddStrategy](../../contract/add-strategy/index.md)
