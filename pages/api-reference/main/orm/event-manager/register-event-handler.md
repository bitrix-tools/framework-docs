---
title: 'Зарегистрировать обработчик события ORM-класса ORM\EventManager::registerEventHandler'
description: 'Метод ORM\EventManager::registerEventHandler сохраняет обработчик события ORM-класса в базе данных. Обработчик получает объект Bitrix\Main\ORM\Event.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ORM\EventManager::registerEventHandler` сохраняет обработчик события ORM-класса в базе данных. Регистрация действует во всех запросах, пока ее не удалит метод [unRegisterEventHandler](un-register-event-handler.md). Вызовите метод один раз в установщике модуля, например в `InstallDB`.

По ORM-классу метод вычисляет код модуля и имя события, например `\Bitrix\Main\User::OnAfterAdd`, и вызывает метод [Bitrix\Main\EventManager::registerEventHandler](../../event-manager/register-event-handler.md). Обработчик получает объект [ORM\Event](../event/index.md).

Сигнатура метода в классе `Bitrix\Main\ORM\EventManager`:

```php
public function registerEventHandler($entity, $eventType, $toModuleId, $toClass = "", $toMethod = "", $sort = 100, $toPath = "", $toMethodArg = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entity\* | `string`, `Bitrix\Main\ORM\Entity`, `Bitrix\Main\ORM\Objectify\EntityObject` | Задает ORM-класс. Подходит имя ORM-класса, например `BookTable::class`, объект `Entity`, имя класса объекта ORM или сам объект ORM |
| eventType\* | `string` | Задает тип события — значение одной из констант `DataManager::EVENT_ON_*`, например `DataManager::EVENT_ON_BEFORE_ADD`. Регистр важен |
| toModuleId\* | `string` | Задает код модуля обработчика. Перед вызовом обработчика метод `send` подключает этот модуль, если это не модуль `main` |
| toClass | `string` | Задает имя класса обработчика. По умолчанию — пустая строка |
| toMethod | `string` | Задает имя статического метода обработчика. По умолчанию — пустая строка |
| sort | `int` | Задает порядок вызова. Метод `send` вызывает обработчик с меньшим значением раньше. По умолчанию — `100` |
| toPath | `string` | Задает путь к файлу, который метод `send` подключает перед вызовом обработчика, если `toModuleId` пустой или равен `main`. Метод ищет файл сначала в `/local/`, затем в `/bitrix/`. По умолчанию — пустая строка |
| toMethodArg | `array` | Задает аргументы, которые метод `send` передаст обработчику перед объектом события. По умолчанию — пустой массив |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

Константы типов событий — в разделе [Типы событий](index.md#event-types).

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Параметр `entity` не ORM-класс, не объект `Entity` и не объект ORM. Сообщение — `Unknown entity value` |
| `Bitrix\Main\ArgumentException` | Значение `eventType` не совпадает ни с одной константой `DataManager::EVENT_ON_*`, в том числе по регистру. Сообщение начинается с `Unknown event type` |

## Особенности

- Если зарегистрировать тот же обработчик повторно, метод не добавляет вторую запись. Поэтому повторный вызов с другим `sort` не меняет порядок вызова. Подробнее — на странице [Bitrix\Main\EventManager::registerEventHandler](../../event-manager/register-event-handler.md).
- Регистрация действует и в других запросах. Класс обработчика должен загружаться автоматически, например из модуля `toModuleId`.
- Метод подключает обработчик только к имени события с пространством имен. Подробнее — в разделе [Отличие от Bitrix\Main\EventManager](index.md#difference).

## Примеры

**Пример.** Код создает временную таблицу и регистрирует статический метод класса обработчиком события `OnAfterAdd` ее ORM-класса. Затем код добавляет запись. Блок `finally` удаляет регистрацию и таблицу:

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
        echo 'Added unit ' . $event->getParameter('fields')['CODE'] . ' with ID ' . $event->getParameter('id');
    }
}

DemoUnitTable::getEntity()->createDbTable();
$eventManager = EventManager::getInstance();

try
{
    $eventManager->registerEventHandler(
        DemoUnitTable::class,
        DataManager::EVENT_ON_AFTER_ADD,
        'main',
        DemoUnitHandler::class,
        'onAfterAdd'
    );

    DemoUnitTable::add(['CODE' => 'kg']);
}
finally
{
    $eventManager->unRegisterEventHandler(
        DemoUnitTable::class,
        DataManager::EVENT_ON_AFTER_ADD,
        'main',
        DemoUnitHandler::class,
        'onAfterAdd'
    );
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `Added unit kg with ID 1`.

## Смотрите также

- [ORM\EventManager::unRegisterEventHandler](un-register-event-handler.md)
- [Bitrix\Main\EventManager::registerEventHandler](../../event-manager/register-event-handler.md)
- [Операции с данными ORM](../../../../orm/entity-operations.md#register-handler)
