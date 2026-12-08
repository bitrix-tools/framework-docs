---
title: Добавить ошибку EventResult::addError
description: Метод ORM\EventResult::addError добавляет ошибку в результат обработчика события ORM и меняет тип результата на ERROR, чтобы остановить операцию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventResult::addError` добавляет ошибку в результат обработчика и меняет тип результата на `ERROR`. Если обработчик события `OnBeforeAdd`, `OnBeforeUpdate` или `OnBeforeDelete` вернул такой результат, `DataManager` не выполняет операцию и возвращает ошибку в результате операции.

Сигнатура метода в классе `Bitrix\Main\ORM\EventResult`:

```php
public function addError(EntityError $error)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| error\* | `Bitrix\Main\ORM\EntityError` | Задает ошибку. Подходит и наследник [FieldError](../fields/field-error/index.md) — ошибка, которая относится к полю |

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `TypeError` | В метод передали объект другого класса, например `Bitrix\Main\Error` |

## Особенности

Каждый вызов добавляет ошибку в конец списка. Метод [setErrors](set-errors.md) заменяет список целиком.

## Примеры

**Пример.** Статический обработчик `onBeforeUpdate` запрещает менять код единицы измерения. Ошибка относится к полю `CODE`. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
use Bitrix\Main\ORM\Event;
use Bitrix\Main\ORM\EventResult;
use Bitrix\Main\ORM\Fields\FieldError;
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

    public static function onBeforeUpdate(Event $event)
    {
        $result = new EventResult();
        $fields = $event->getParameter('fields');

        if (isset($fields['CODE']))
        {
            $result->addError(new FieldError(
                $event->getEntity()->getField('CODE'),
                'Unit code cannot be changed'
            ));
        }

        return $result;
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $id = DemoUnitTable::add(['CODE' => 'kg', 'NAME' => 'Kilogram'])->getId();

    $result = DemoUnitTable::update($id, ['CODE' => 'kilo']);
    if (!$result->isSuccess())
    {
        $error = $result->getErrors()[0];
        echo $error->getField()->getName() . ': ' . $error->getMessage() . "\n";
    }

    echo DemoUnitTable::getRowById($id)['CODE'];
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
CODE: Unit code cannot be changed
kg
```

## Смотрите также

- [EventResult::setErrors](set-errors.md)
- [EventResult::getErrors](get-errors.md)
- [Event::getErrors](../event/get-errors.md)
- [FieldError](../fields/field-error/index.md)
