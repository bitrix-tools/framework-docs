---
title: 'ORM\EventManager — обработчики событий ORM-класса'
description: 'Класс Bitrix\Main\ORM\EventManager подключает обработчики событий ORM-класса на время запроса или постоянно. Класс строит имя события по ORM-классу и передает вызов в Bitrix\Main\EventManager.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ORM\EventManager` подключает обработчики событий `add`, `update` и `delete` конкретного ORM-класса. Первым аргументом методы принимают ORM-класс, например `BookTable::class`, вторым — тип события из констант `DataManager::EVENT_ON_*`. Объект класса один на запрос. Метод [getInstance](get-instance.md) возвращает этот объект.

Класс не хранит обработчики сам. По ORM-классу он вычисляет код модуля и имя события и вызывает одноименный метод [Bitrix\Main\EventManager](../../event-manager/index.md). Поэтому обработчики подключают так же:

- на время запроса — методом [addEventHandler](add-event-handler.md), например в `init.php` или `include.php` модуля,
- постоянно — методом [registerEventHandler](register-event-handler.md) в установщике модуля. Регистрация хранится в базе данных, пока ее не удалит метод [unRegisterEventHandler](un-register-event-handler.md).

Обработчик получает объект [ORM\Event](../event/index.md). Обработчик возвращает изменения полей и ошибки в объекте [ORM\EventResult](../event-result/index.md).

Подробнее — в разделе [Зарегистрировать обработчик](../../../../orm/entity-operations.md#register-handler) статьи об операциях с данными.

### Отличие от Bitrix\Main\EventManager {#difference}

Методы `Bitrix\Main\EventManager` принимают код модуля и имя события. Методы `ORM\EventManager` вычисляют их по ORM-классу:

- Код модуля — по пространству имен класса. Для `Bitrix\Main\UserTable` это `main`, для `Partner\Catalog\UnitTable` — `partner.catalog`. Для класса без пространства имен код модуля — пустая строка.
- Имя события — из пространства имен, имени объекта `Entity`, разделителя `::` и типа события. Для `Bitrix\Main\UserTable` и `OnAfterAdd` это `\Bitrix\Main\User::OnAfterAdd`.

Класс `DataManager` отправляет каждое событие в двух вариантах имени — с пространством имен и без него, например `UserOnAfterAdd`. Методы `ORM\EventManager` подключают обработчик только к варианту с пространством имен.

У класса нет методов `send`, `findEventHandlers` и методов с суффиксом `Compatible`. Обработчик всегда получает объект события. Чтобы найти обработчики, вызовите [Bitrix\Main\EventManager::findEventHandlers](../../event-manager/find-event-handlers.md) с кодом модуля и полным именем события.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getInstance](get-instance.md) | Возвращает объект класса | |
| [addEventHandler](add-event-handler.md) | Добавляет обработчик события ORM-класса на время запроса | |
| [removeEventHandler](remove-event-handler.md) | Удаляет по ключу обработчик, который добавили в текущем запросе | |
| [registerEventHandler](register-event-handler.md) | Сохраняет обработчик события ORM-класса в базе данных | |
| [unRegisterEventHandler](un-register-event-handler.md) | Удаляет регистрацию обработчика из базы данных | |

## Типы событий {#event-types}

Методы принимают тип события только из констант `Bitrix\Main\ORM\Data\DataManager`. Регистр важен. Для значения `onAfterAdd` методы выбрасывают исключение.

| Константа | Значение |
| --- | --- |
| `EVENT_ON_BEFORE_ADD` | `OnBeforeAdd` |
| `EVENT_ON_ADD` | `OnAdd` |
| `EVENT_ON_AFTER_ADD` | `OnAfterAdd` |
| `EVENT_ON_BEFORE_UPDATE` | `OnBeforeUpdate` |
| `EVENT_ON_UPDATE` | `OnUpdate` |
| `EVENT_ON_AFTER_UPDATE` | `OnAfterUpdate` |
| `EVENT_ON_BEFORE_DELETE` | `OnBeforeDelete` |
| `EVENT_ON_DELETE` | `OnDelete` |
| `EVENT_ON_AFTER_DELETE` | `OnAfterDelete` |

Когда срабатывает каждое событие и какие параметры оно передает — в разделе [События](../../../../orm/entity-operations.md#events) статьи об операциях с данными.

## Примеры

**Пример.** Код создает временную таблицу, добавляет обработчик `OnAfterAdd` ее ORM-класса и добавляет запись. Обработчик выводит имя события и код записи. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Event;
use Bitrix\Main\ORM\EventManager;
use Bitrix\Main\ORM\Fields\IntegerField;
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitTable extends DataManager
{
    public static function getTableName()
    {
        return 'demo_api_units';
    }

    public static function getMap()
    {
        return [
            (new IntegerField('ID'))->configurePrimary()->configureAutocomplete(),
            new StringField('CODE'),
        ];
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    EventManager::getInstance()->addEventHandler(
        DemoUnitTable::class,
        DataManager::EVENT_ON_AFTER_ADD,
        function (Event $event)
        {
            echo $event->getEventType() . ': ' . $event->getParameter('fields')['CODE'];
        }
    );

    DemoUnitTable::add(['CODE' => 'kg']);
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `\DemoUnit::OnAfterAdd: kg`.

Код объявляет класс `DemoUnitTable` без пространства имен, поэтому имя события начинается с `\DemoUnit`.

## Смотрите также

- [Bitrix\Main\EventManager](../../event-manager/index.md)
- [ORM\Event](../event/index.md)
- [ORM\EventResult](../event-result/index.md)
- [Операции с данными ORM](../../../../orm/entity-operations.md)
