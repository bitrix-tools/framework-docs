---
title: Задать формат хранения множественных значений UserFieldTable::setMultipleFieldSerialization
description: Метод UserFieldTable::setMultipleFieldSerialization настраивает поле ORM так, чтобы оно хранило список значений пользовательского поля одной строкой.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldTable::setMultipleFieldSerialization` настраивает поле ORM, которое хранит все значения множественного пользовательского поля одной строкой. Формат строки зависит от типа одного значения.

ORM вызывает метод сама, когда подключает пользовательские поля методом [attachFields](attach-fields.md). Вручную вызывайте его, если сами описываете колонку со списком значений пользовательского поля.

Сигнатура метода в классе `Bitrix\Main\UserFieldTable`:

```php
public static function setMultipleFieldSerialization(ORM\Fields\Field $entityField, $fieldAsType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

#|
|| Параметр | Тип | Описание ||
|| entityField\* | `Bitrix\Main\ORM\Fields\Field` | Задает поле, которое хранит список, например [ArrayField](../orm/fields/array-field/index.md) или `TextField`. Метод меняет этот объект ||
|| fieldAsType\* | `Bitrix\Main\ORM\Fields\Field`, `array` | Задает тип одного значения списка:

- объект поля ORM, например `DateField`,
- массив с описанием пользовательского поля из `$USER_FIELD_MANAGER->GetUserFields()` ||
|#

Тип параметра `fieldAsType` в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает. Он меняет поле `entityField` в зависимости от типа значения:

| Тип значения | Как поле хранит список |
| --- | --- |
| `DatetimeField` | Строкой из [serializeMultipleDatetime](serialize-multiple-datetime.md). При чтении поле вызывает [unserializeMultipleDatetime](unserialize-multiple-datetime.md) |
| `DateField` | Строкой из [serializeMultipleDate](serialize-multiple-date.md). При чтении поле вызывает [unserializeMultipleDate](unserialize-multiple-date.md) |
| Остальные типы | Строкой функции PHP `serialize`. Для `ArrayField` метод вызывает [configureSerializationPhp](../orm/fields/array-field/configure-serialization-php.md), для других полей — `setSerialized` |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Код передал массив без ключа `USER_TYPE` или с неизвестным базовым типом |

## Особенности

Массив из `UserFieldTable::getList`, [getFieldData](get-field-data.md) или `CUserTypeEntity::GetByID` не подходит для параметра `fieldAsType`. В нем нет ключа `USER_TYPE` с описанием типа. Возьмите описание из метода `GetUserFields` менеджера полей или передайте объект поля.

## Примеры

**Пример.** Код настраивает поле `CHECK_DATES` для списка дат и преобразует список в строку для хранения:

```php
<?php
use Bitrix\Main\ORM\Fields\ArrayField;
use Bitrix\Main\ORM\Fields\DateField;
use Bitrix\Main\Type\Date;
use Bitrix\Main\UserFieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new ArrayField('CHECK_DATES');

UserFieldTable::setMultipleFieldSerialization($field, new DateField('CHECK_DATE'));

echo $field->encode([
    new Date('2027-03-01', 'Y-m-d'),
    new Date('2027-04-01', 'Y-m-d'),
]);
```

Код выведет `a:2:{i:0;s:10:"2027-03-01";i:1;s:10:"2027-04-01";}`.

## Смотрите также

- [UserFieldTable::attachFields](attach-fields.md)
- [ArrayField](../orm/fields/array-field/index.md)
