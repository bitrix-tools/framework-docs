---
title: Добавить поле, которое нужно убрать из операции EventResult::unsetField
description: Метод ORM\EventResult::unsetField добавляет одно поле в список полей, которые ORM уберет из данных add или update.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventResult::unsetField` добавляет одно поле в список полей, которые нужно убрать из данных операции. Используйте метод, когда обработчик решает по каждому полю отдельно. Чтобы задать список целиком, используйте метод [unsetFields](unset-fields.md).

Сигнатура метода в классе `Bitrix\Main\ORM\EventResult`:

```php
public function unsetField($fieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Задает имя поля, например `CODE` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Класс `DataManager` учитывает поле так же, как поля из `unsetFields`, — только в событиях `OnBeforeAdd` и `OnBeforeUpdate` и без ошибки. Он пропускает имя поля, которого нет в ORM-классе.

## Примеры

**Пример.** Статический обработчик `onBeforeUpdate` пропускает пустые значения. Поле с пустой строкой не перезаписывает сохраненное значение. Блок `finally` удаляет таблицу:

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
            new StringField('CODE'),
            new StringField('NAME'),
        ];
    }

    public static function onBeforeUpdate(Event $event)
    {
        $result = new EventResult();

        foreach ($event->getParameter('fields') as $fieldName => $value)
        {
            if ($value === '')
            {
                $result->unsetField($fieldName);
            }
        }

        return $result;
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $id = DemoUnitTable::add(['CODE' => 'kg', 'NAME' => 'Kilogram'])->getId();

    DemoUnitTable::update($id, ['CODE' => '', 'NAME' => 'Kilogram (SI)']);
    $row = DemoUnitTable::getRowById($id);

    echo $row['CODE'] . ' ' . $row['NAME'];
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `kg Kilogram (SI)`.

## Смотрите также

- [EventResult::unsetFields](unset-fields.md)
- [EventResult::getUnset](get-unset.md)
