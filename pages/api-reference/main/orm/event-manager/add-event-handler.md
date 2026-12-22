---
title: 'Добавить обработчик события ORM-класса ORM\EventManager::addEventHandler'
description: 'Метод ORM\EventManager::addEventHandler добавляет обработчик события ORM-класса до конца запроса. Обработчик получает объект Bitrix\Main\ORM\Event.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ORM\EventManager::addEventHandler` добавляет обработчик события ORM-класса до конца текущего запроса. По ORM-классу метод вычисляет код модуля и имя события, например `\Bitrix\Main\User::OnAfterAdd`, и вызывает метод [Bitrix\Main\EventManager::addEventHandler](../../event-manager/add-event-handler.md). Метод не сохраняет обработчик в базе данных, поэтому вызывайте его в каждом запросе, например в `init.php`.

Сигнатура метода в классе `Bitrix\Main\ORM\EventManager`:

```php
public function addEventHandler($entity, $eventType, $callback, $includeFile = false, $sort = 100)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entity\* | `string`, `Bitrix\Main\ORM\Entity`, `Bitrix\Main\ORM\Objectify\EntityObject` | Задает ORM-класс. Подходит имя ORM-класса, например `BookTable::class`, объект `Entity`, имя класса объекта ORM или сам объект ORM |
| eventType\* | `string` | Задает тип события — значение одной из констант `DataManager::EVENT_ON_*`, например `DataManager::EVENT_ON_AFTER_ADD`. Регистр важен |
| callback\* | `callable` | Задает обработчик — функцию, замыкание или массив `[класс, метод]`. Обработчик получает объект [ORM\Event](../event/index.md) |
| includeFile | `string`, `false` | Задает полный путь к файлу, который метод `send` подключит перед вызовом обработчика, если файл существует. По умолчанию — `false` |
| sort | `int` | Задает порядок вызова. Метод `send` вызывает обработчик с меньшим значением раньше. По умолчанию — `100` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

Константы типов событий — в разделе [Типы событий](index.md#event-types).

## Возвращаемое значение

Метод возвращает целочисленный ключ обработчика. Передайте ключ в [removeEventHandler](remove-event-handler.md), чтобы удалить обработчик.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Параметр `entity` не ORM-класс, не объект `Entity` и не объект ORM. Сообщение — `Unknown entity value` |
| `Bitrix\Main\ArgumentException` | Значение `eventType` не совпадает ни с одной константой `DataManager::EVENT_ON_*`, в том числе по регистру. Сообщение начинается с `Unknown event type` |

## Особенности

- Метод подключает обработчик только к имени события с пространством имен. Класс `DataManager` отправляет и вариант без пространства имен, например `UserOnAfterAdd`, но этот обработчик его не получит. Подробнее — в разделе [Отличие от Bitrix\Main\EventManager](index.md#difference).
- Чтобы изменить поля или прервать операцию в `OnBeforeAdd`, `OnBeforeUpdate` или `OnBeforeDelete`, обработчик возвращает объект [ORM\EventResult](../event-result/index.md).

## Примеры

**Пример.** Код создает временную таблицу и добавляет обработчик `OnBeforeAdd` ее ORM-класса. Обработчик переводит код в верхний регистр. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Event;
use Bitrix\Main\ORM\EventManager;
use Bitrix\Main\ORM\EventResult;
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
        DataManager::EVENT_ON_BEFORE_ADD,
        function (Event $event)
        {
            $result = new EventResult();
            $result->modifyFields(['CODE' => mb_strtoupper($event->getParameter('fields')['CODE'])]);

            return $result;
        }
    );

    $id = DemoUnitTable::add(['CODE' => 'kg'])->getId();

    echo DemoUnitTable::getRowById($id)['CODE'];
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `KG`.

## Смотрите также

- [ORM\EventManager::removeEventHandler](remove-event-handler.md)
- [ORM\EventManager::registerEventHandler](register-event-handler.md)
- [ORM\EventResult::modifyFields](../event-result/modify-fields.md)
