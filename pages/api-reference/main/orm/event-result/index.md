---
title: EventResult — результат обработчика события ORM
description: Класс Bitrix\Main\ORM\EventResult передает из обработчика события ORM ошибки, новые значения полей и поля, которые нужно исключить из операции.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 12.0.7

{% endnote %}

## Когда использовать

Обработчик события ORM возвращает объект `EventResult`, чтобы остановить операцию ошибкой, изменить значения полей или исключить поля из операции. Класс `DataManager` читает результаты обработчиков методами объекта [ORM\Event](../event/index.md). Ошибки он получает методом [getErrors](../event/get-errors.md), изменения полей — методом [mergeObjectFields](../event/merge-object-fields.md).

Класс наследует [Bitrix\Main\EventResult](../../event-result/index.md) — общий результат обработчика любого события. Отличия ORM-результата:

- конструктор не принимает аргументов и создает результат с типом `SUCCESS`,
- результат хранит ошибки, новые значения полей и имена полей, которые нужно убрать из операции,
- методы [addError](add-error.md) и [setErrors](set-errors.md) меняют тип результата на `ERROR`.

Обработчик события ORM должен вернуть именно `Bitrix\Main\ORM\EventResult`. Ядро обрабатывает чужой результат по-разному:

- Если статический метод ORM-класса, например `onBeforeUpdate`, вернул результат другого класса, ядро заменяет его пустым `Bitrix\Main\ORM\EventResult` с типом `SUCCESS`. Ошибка из такого результата пропадает, и ORM выполняет операцию.
- Если обработчик, который зарегистрировали через `EventManager`, вернул `Bitrix\Main\EventResult` с типом `ERROR`, метод [Event::getErrors](../event/get-errors.md) завершится ошибкой PHP. В событиях `OnBeforeAdd` и `OnBeforeUpdate` ошибка PHP возникает при любом типе результата, потому что у `Bitrix\Main\EventResult` нет метода `getUnset`.

Старое имя класса `Bitrix\Main\Entity\EventResult` работает как псевдоним.

Подробнее — в разделе [События](../../../../orm/entity-operations.md#events) статьи об операциях с данными.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [setErrors](set-errors.md) | Заменяет список ошибок и меняет тип результата на `ERROR` | 14.0.4 |
| [addError](add-error.md) | Добавляет ошибку и меняет тип результата на `ERROR` | |
| [getErrors](get-errors.md) | Возвращает ошибки результата | |
| [modifyFields](modify-fields.md) | Задает новые значения полей | 14.0.4 |
| [getModified](get-modified.md) | Возвращает новые значения полей | |
| [unsetFields](unset-fields.md) | Задает список полей, которые нужно убрать из операции | 14.5.1 |
| [unsetField](unset-field.md) | Добавляет поле в список полей, которые нужно убрать из операции | |
| [getUnset](get-unset.md) | Возвращает имена полей, которые нужно убрать из операции | |

## Что ядро берет из результата

Класс `DataManager` читает ошибки и изменения полей не во всех событиях.

| Событие | Что ядро делает с ошибками | Что ядро делает с изменениями полей |
| --- | --- | --- |
| `OnBeforeAdd`, `OnBeforeUpdate` | Останавливает операцию | Применяет к объекту записи до проверки полей |
| `OnBeforeDelete` | Останавливает удаление | Не применяет |
| `OnAdd`, `OnUpdate`, `OnDelete`, `OnAfterAdd`, `OnAfterUpdate`, `OnAfterDelete` | Не читает | Не применяет |

Из одного результата ядро сначала убирает поля из [getUnset](get-unset.md), затем записывает значения из [getModified](get-modified.md).

**Пример.** Статический обработчик `onBeforeAdd` приводит код единицы измерения к нижнему регистру и запрещает добавлять запись без названия. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\EntityError;
use Bitrix\Main\ORM\Event;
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
            new StringField('NAME'),
        ];
    }

    public static function onBeforeAdd(Event $event)
    {
        $result = new EventResult();
        $fields = $event->getParameter('fields');

        if (($fields['NAME'] ?? '') === '')
        {
            $result->addError(new EntityError('Unit name is required'));

            return $result;
        }

        $result->modifyFields(['CODE' => mb_strtolower($fields['CODE'])]);

        return $result;
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $id = DemoUnitTable::add(['CODE' => 'KG', 'NAME' => 'Kilogram'])->getId();
    echo DemoUnitTable::getRowById($id)['CODE'] . "\n";

    $result = DemoUnitTable::add(['CODE' => 'LB']);
    echo implode(', ', $result->getErrorMessages());
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
kg
Unit name is required
```

## Наследование

Класс наследует [Bitrix\Main\EventResult](../../event-result/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| `__construct()` | Не принимает аргументов. Создает результат с типом `SUCCESS`, без данных, кода модуля и обработчика |

### Унаследованные методы

Методы [getType](../../event-result/get-type.md), [getParameters](../../event-result/get-parameters.md), [getModuleId](../../event-result/get-module-id.md) и [getHandler](../../event-result/get-handler.md) работают как в классе [Bitrix\Main\EventResult](../../event-result/index.md). Константы `SUCCESS` и `ERROR` объявлены там же.

## Смотрите также

- [ORM\Event](../event/index.md)
- [Bitrix\Main\EventResult](../../event-result/index.md)
- [UpdateResult](../data/update-result/index.md)
- [Операции с сущностями и события](../../../../orm/entity-operations.md)
