---
title: 'Удалить обработчик события ORM-класса ORM\EventManager::removeEventHandler'
description: 'Метод ORM\EventManager::removeEventHandler удаляет обработчик события ORM-класса, добавленный в текущем запросе, по ключу.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ORM\EventManager::removeEventHandler` удаляет обработчик события ORM-класса по ключу. Метод [addEventHandler](add-event-handler.md) возвращает этот ключ. По ORM-классу метод вычисляет код модуля и имя события и вызывает метод [Bitrix\Main\EventManager::removeEventHandler](../../event-manager/remove-event-handler.md). Чтобы удалить обработчик из базы данных, используйте [unRegisterEventHandler](un-register-event-handler.md).

Сигнатура метода в классе `Bitrix\Main\ORM\EventManager`:

```php
public function removeEventHandler($entity, $eventType, $iEventHandlerKey)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entity\* | `string`, `Bitrix\Main\ORM\Entity`, `Bitrix\Main\ORM\Objectify\EntityObject` | Задает ORM-класс — тот же, что при добавлении обработчика. Подходит имя ORM-класса, объект `Entity`, имя класса объекта ORM или сам объект ORM |
| eventType\* | `string` | Задает тип события — значение одной из констант `DataManager::EVENT_ON_*`. Регистр важен |
| iEventHandlerKey\* | `int` | Задает ключ обработчика, который вернул метод `addEventHandler` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `true`, если нашел обработчик с таким ключом и удалил его. Иначе метод возвращает `false`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Параметр `entity` не ORM-класс, не объект `Entity` и не объект ORM. Сообщение — `Unknown entity value` |
| `Bitrix\Main\ArgumentException` | Значение `eventType` не совпадает ни с одной константой `DataManager::EVENT_ON_*`, в том числе по регистру. Сообщение начинается с `Unknown event type` |

## Примеры

**Пример.** Обработчик события `OnAfterAdd` временной таблицы считает новые записи. Код добавляет обработчик и запись, удаляет обработчик и добавляет еще одну запись. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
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
    $eventManager = EventManager::getInstance();
    $count = 0;

    $key = $eventManager->addEventHandler(
        DemoUnitTable::class,
        DataManager::EVENT_ON_AFTER_ADD,
        function () use (&$count)
        {
            $count++;
        }
    );

    DemoUnitTable::add(['CODE' => 'kg']);

    var_dump($eventManager->removeEventHandler(DemoUnitTable::class, DataManager::EVENT_ON_AFTER_ADD, $key));
    var_dump($eventManager->removeEventHandler(DemoUnitTable::class, DataManager::EVENT_ON_AFTER_ADD, $key));

    DemoUnitTable::add(['CODE' => 'g']);

    echo 'Counted: ' . $count;
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
bool(true)
bool(false)
Counted: 1
```

Второй вызов `removeEventHandler` вернул `false`, потому что обработчика с этим ключом уже нет. Обработчик не посчитал вторую запись.

## Смотрите также

- [ORM\EventManager::addEventHandler](add-event-handler.md)
- [Bitrix\Main\EventManager::removeEventHandler](../../event-manager/remove-event-handler.md)
