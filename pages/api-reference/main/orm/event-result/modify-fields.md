---
title: Задать новые значения полей EventResult::modifyFields
description: Метод ORM\EventResult::modifyFields задает значения полей, которые ORM запишет вместо переданных в add или update.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 14.0.4

{% endnote %}

Метод `EventResult::modifyFields` задает новые значения полей. Если обработчик события `OnBeforeAdd` или `OnBeforeUpdate` вернул такой результат, `DataManager` записывает эти значения в объект записи до проверки полей. Так обработчик нормализует данные, например убирает пробелы или приводит регистр.

Сигнатура метода в классе `Bitrix\Main\ORM\EventResult`:

```php
public function modifyFields(array $fields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fields\* | `array` | Задает новые значения массивом `имя поля => значение`. Можно передать и поле, которого не было в данных операции |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод заменяет набор изменений, а не дополняет его. При повторном вызове первый набор пропадет.
- В событиях, кроме `OnBeforeAdd` и `OnBeforeUpdate`, класс `DataManager` не применяет изменения.
- Если в массиве есть поле, которого нет в ORM-классе, `add` или `update` выбросит `Bitrix\Main\ArgumentException`.
- В событии `OnBeforeUpdate` поле первичного ключа менять нельзя, иначе `update` выбросит `Bitrix\Main\SystemException`.

## Примеры

**Пример.** Статический обработчик `onBeforeAdd` убирает пробелы по краям названия и заполняет код, если его не передали. Блок `finally` удаляет таблицу:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\ORM\Data\DataManager;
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
            (new StringField('CODE'))->configureRequired(),
            new StringField('NAME'),
        ];
    }

    public static function onBeforeAdd(Event $event)
    {
        $result = new EventResult();
        $fields = $event->getParameter('fields');

        $name = trim($fields['NAME'] ?? '');
        $changes = ['NAME' => $name];
        if (($fields['CODE'] ?? '') === '')
        {
            $changes['CODE'] = mb_strtolower(mb_substr($name, 0, 2));
        }

        $result->modifyFields($changes);

        return $result;
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $id = DemoUnitTable::add(['NAME' => '  Kilogram  '])->getId();
    $row = DemoUnitTable::getRowById($id);

    echo $row['CODE'] . ' [' . $row['NAME'] . ']';
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `ki [Kilogram]`.

Поле `CODE` обязательное, но ORM добавил запись, потому что обработчик заполнил поле до проверки.

## Смотрите также

- [EventResult::getModified](get-modified.md)
- [EventResult::unsetFields](unset-fields.md)
- [Event::mergeObjectFields](../event/merge-object-fields.md)
- [Изменить данные перед сохранением](../../../../orm/entity-operations.md#modify-fields)
