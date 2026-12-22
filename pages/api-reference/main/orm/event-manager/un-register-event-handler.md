---
title: 'Удалить регистрацию обработчика события ORM-класса ORM\EventManager::unRegisterEventHandler'
description: 'Метод ORM\EventManager::unRegisterEventHandler удаляет из базы данных регистрацию обработчика события ORM-класса.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ORM\EventManager::unRegisterEventHandler` удаляет из базы данных регистрацию обработчика события ORM-класса, которую создал метод [registerEventHandler](register-event-handler.md). Вызовите метод в установщике модуля, когда модуль удаляют, например в `UnInstallDB`.

По ORM-классу метод вычисляет код модуля и имя события и вызывает метод [Bitrix\Main\EventManager::unRegisterEventHandler](../../event-manager/un-register-event-handler.md).

Сигнатура метода в классе `Bitrix\Main\ORM\EventManager`:

```php
public function unRegisterEventHandler($entity, $eventType, $toModuleId, $toClass = "", $toMethod = "", $toPath = "", $toMethodArg = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entity\* | `string`, `Bitrix\Main\ORM\Entity`, `Bitrix\Main\ORM\Objectify\EntityObject` | Задает ORM-класс. Подходит имя ORM-класса, объект `Entity`, имя класса объекта ORM или сам объект ORM |
| eventType\* | `string` | Задает тип события — значение одной из констант `DataManager::EVENT_ON_*`. Регистр важен |
| toModuleId\* | `string` | Задает код модуля обработчика |
| toClass | `string` | Задает имя класса обработчика. По умолчанию — пустая строка |
| toMethod | `string` | Задает имя метода обработчика. По умолчанию — пустая строка |
| toPath | `string` | Задает путь к файлу обработчика. По умолчанию — пустая строка |
| toMethodArg | `array` | Задает аргументы обработчика. По умолчанию — пустой массив |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает. Он не сообщает, нашлась ли регистрация.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Параметр `entity` не ORM-класс, не объект `Entity` и не объект ORM. Сообщение — `Unknown entity value` |
| `Bitrix\Main\ArgumentException` | Значение `eventType` не совпадает ни с одной константой `DataManager::EVENT_ON_*`, в том числе по регистру. Сообщение начинается с `Unknown event type` |

## Особенности

Метод удаляет записи, у которых совпадают все переданные значения. Пустое значение параметра совпадает только с пустым значением в записи. Поэтому передайте те же `toClass`, `toMethod`, `toPath` и `toMethodArg`, что и при регистрации. Иначе запись останется в базе данных.

## Примеры

**Пример.** Код регистрирует обработчик события `OnAfterAdd` временной таблицы и удаляет регистрацию. После удаления код добавляет запись, и обработчик не срабатывает. Блок `finally` удаляет регистрацию еще раз, если код прервался раньше, и удаляет таблицу:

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

final class DemoUnitHandler
{
    public static function onAfterAdd(Event $event): void
    {
        echo 'Handler called';
    }
}

DemoUnitTable::getEntity()->createDbTable();
$eventManager = EventManager::getInstance();
$handler = [DemoUnitTable::class, DataManager::EVENT_ON_AFTER_ADD, 'main', DemoUnitHandler::class, 'onAfterAdd'];

try
{
    $eventManager->registerEventHandler(...$handler);
    $eventManager->unRegisterEventHandler(...$handler);

    $id = DemoUnitTable::add(['CODE' => 'kg'])->getId();
    echo 'Added ID ' . $id;
}
finally
{
    $eventManager->unRegisterEventHandler(...$handler);
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `Added ID 1`.

## Смотрите также

- [ORM\EventManager::registerEventHandler](register-event-handler.md)
- [Bitrix\Main\EventManager::unRegisterEventHandler](../../event-manager/un-register-event-handler.md)
