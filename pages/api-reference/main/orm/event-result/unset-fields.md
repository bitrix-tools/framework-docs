---
title: Задать поля, которые нужно убрать из операции EventResult::unsetFields
description: Метод ORM\EventResult::unsetFields задает список полей, которые ORM уберет из данных add или update без ошибки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 14.5.1

{% endnote %}

Метод `EventResult::unsetFields` задает список полей, которые нужно убрать из данных операции. Если обработчик события `OnBeforeAdd` или `OnBeforeUpdate` вернул такой результат, `DataManager` убирает эти поля из объекта записи и не записывает их. Ошибки при этом нет. Чтобы добавить к списку одно поле, используйте метод [unsetField](unset-field.md).

Сигнатура метода в классе `Bitrix\Main\ORM\EventResult`:

```php
public function unsetFields(array $fields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fields\* | `array` | Задает имена полей, например `['CODE', 'NAME']` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод заменяет список, а не дополняет его. Поля, которые добавили раньше методом `unsetField`, пропадут.
- Класс `DataManager` без ошибки пропускает имена полей, которых нет в ORM-классе.
- Если после исключения в `update` не осталось полей, ORM не меняет запись. Результат при этом успешный, но без первичного ключа, и [UpdateResult::getPrimary](../data/update-result/get-primary.md) вернет `null`. В `add` и `updateMulti` такая ситуация дает ошибку `There is no data to add.`.
- Если то же поле передали и в [modifyFields](modify-fields.md), поле получит значение из `modifyFields`, потому что ядро сначала убирает поля, затем записывает новые значения.

## Примеры

**Пример.** Статический обработчик `onBeforeUpdate` пропускает изменение кода единицы измерения без ошибки. ORM записывает остальные поля. Блок `finally` удаляет таблицу:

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
        $result->unsetFields(['CODE']);

        return $result;
    }
}

DemoUnitTable::getEntity()->createDbTable();

try
{
    $id = DemoUnitTable::add(['CODE' => 'kg', 'NAME' => 'Kilogram'])->getId();

    $result = DemoUnitTable::update($id, ['CODE' => 'kilo', 'NAME' => 'Kilogram (SI)']);
    $row = DemoUnitTable::getRowById($id);

    echo var_export($result->isSuccess(), true) . ' ' . $row['CODE'] . ' ' . $row['NAME'];
}
finally
{
    Application::getConnection()->dropTable(DemoUnitTable::getTableName());
}
```

Код выведет `true kg Kilogram (SI)`.

## Смотрите также

- [EventResult::unsetField](unset-field.md)
- [EventResult::getUnset](get-unset.md)
- [EventResult::modifyFields](modify-fields.md)
- [Event::mergeObjectFields](../event/merge-object-fields.md)
