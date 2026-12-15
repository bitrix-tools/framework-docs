---
title: Получить значение по умолчанию BaseType::getDefaultValue
description: Метод BaseType::getDefaultValue возвращает значение пользовательского поля по умолчанию из настройки DEFAULT_VALUE, а для множественного поля — массив с этим значением.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::getDefaultValue` возвращает значение по умолчанию из настроек поля.

Ядро вызывает метод, когда подключает пользовательские поля к ORM-классу, и записывает результат в значение по умолчанию поля ORM. Модуль CRM заполняет этим значением поля новой компании, если код не передал их сам.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function getDefaultValue(array $userField, array $additionalParameters = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает описание поля. Метод читает ключи `SETTINGS` и `MULTIPLE` |
| additionalParameters | `array` | Задает дополнительные параметры. Они нужны наследникам, класс `BaseType` их не использует. По умолчанию — пустой массив |

Передавайте описание с ключом `MULTIPLE`. Без него PHP выдает предупреждение.

## Возвращаемое значение

| Поле | Что возвращает метод |
| --- | --- |
| Одиночное | Значение `SETTINGS['DEFAULT_VALUE']` или `null`, если такой настройки нет |
| Множественное | Массив из одного элемента — того же значения или `null` |

## Особенности

- Класс `EnumType` переопределяет метод и возвращает идентификаторы вариантов списка с признаком «по умолчанию».
- Классы `DateType` и `DateTimeType` переводят сохраненную дату в формат сайта. Если в настройках выбрано текущее время, метод возвращает его.
- Компоненты вывода не вызывают `getDefaultValue`. Они определяют значение сами. Порядок описан в разделе [Откуда компонент берет значение](index.md#value).

## Примеры

**Пример.** Код получает значение по умолчанию для одиночного и множественного поля:

```php
<?php
use Bitrix\Main\UserField\Types\StringType;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$userField = [
    'USER_TYPE_ID' => 'string',
    'MULTIPLE' => 'N',
    'SETTINGS' => ['DEFAULT_VALUE' => 'kg'],
];

echo Json::encode(StringType::getDefaultValue($userField)) . PHP_EOL;

$userField['MULTIPLE'] = 'Y';

echo Json::encode(StringType::getDefaultValue($userField));
```

Код выведет:

```text
"kg"
["kg"]
```

## Смотрите также

- [Описание поля](index.md#user-field)
- [UserFieldTable::attachFields](../../../user-field-table/attach-fields.md)
