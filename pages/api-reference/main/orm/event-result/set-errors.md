---
title: Задать список ошибок EventResult::setErrors
description: Метод ORM\EventResult::setErrors заменяет список ошибок результата обработчика события ORM и меняет тип результата на ERROR.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 14.0.4

{% endnote %}

Метод `EventResult::setErrors` заменяет список ошибок результата и меняет тип результата на `ERROR`. Метод нужен, если обработчик собрал ошибки в массив, например после проверки нескольких полей. Чтобы добавить к списку одну ошибку, используйте метод [addError](add-error.md).

Сигнатура метода в классе `Bitrix\Main\ORM\EventResult`:

```php
public function setErrors(array $errors)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| errors\* | `array` | Задает массив объектов `Bitrix\Main\ORM\EntityError` или [FieldError](../fields/field-error/index.md). Метод не проверяет элементы массива |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Ранее добавленные ошибки пропадают.
- Метод меняет тип на `ERROR` и для пустого массива. ORM при этом не останавливает операцию. Метод [Event::getErrors](../event/get-errors.md) не добавит в результат операции ни одной ошибки, и `isSuccess` вернет `true`.

## Примеры

**Пример.** Статический обработчик `onBeforeAdd` проверяет два поля, собирает ошибки в массив и передает их одним вызовом. Блок `finally` удаляет таблицу:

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

    public static function onBeforeAdd(Event $event)
    {
        $result = new EventResult();
        $fields = $event->getParameter('fields');
        $errors = [];

        foreach (['CODE', 'NAME'] as $fieldName)
        {
            if (($fields[$fieldName] ?? '') === '')
            {
                $errors[] = new FieldError(
                    $event->getEntity()->getField($fieldName),
                    'Field ' . $fieldName . ' is empty'
                );
            }
        }

        if (!empty($errors))
        {
            $result->setErrors($errors);
        }

        return $result;
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $result = DemoUnitTable::add(['CODE' => '']);
    echo implode("\n", $result->getErrorMessages());
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет:

```text
Field CODE is empty
Field NAME is empty
```

Обработчик вызывает `setErrors` только для непустого массива. Без этой проверки результат получит тип `ERROR` и для записи без ошибок.

## Смотрите также

- [EventResult::addError](add-error.md)
- [EventResult::getErrors](get-errors.md)
- [Event::getErrors](../event/get-errors.md)
