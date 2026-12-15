---
title: Получить HTML контрола для административного списка BaseType::getAdminListEditHTML
description: Метод BaseType::getAdminListEditHTML вызывает renderAdminListEdit и возвращает HTML контрола для правки значения в строке административного списка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::getAdminListEditHTML` возвращает HTML контрола для ячейки административного списка. Для этого метод вызывает [renderAdminListEdit](render-admin-list-edit.md) с теми же аргументами.

Метод менеджера полей `AddUserField` получает контрол через `getAdminListEditHTML`, когда строка списка открыта на правку.

Чтобы изменить контрол одного значения, переопределите `renderAdminListEdit`. Чтобы вывести все значения множественного поля одним контролом, объявите в типе статический метод `getAdminListEditHtmlMulty`. Так делает класс `EnumType` — он выводит один список с выбором нескольких вариантов.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function getAdminListEditHTML(array $userField, ?array $additionalParameters)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters\* | `array`, `null` | Задает дополнительные параметры компонента — `NAME` и `VALUE` |

## Возвращаемое значение

Метод возвращает строку с HTML — результат `renderAdminListEdit`. Сигнатура PHP не объявляет тип результата.

## Особенности

Если тип не объявляет `getAdminListEditHtmlMulty`, менеджер выводит множественное поле таблицей. В каждой строке таблицы — контрол одного значения, внизу — пустой контрол и кнопка «Добавить».

## Примеры

**Пример.** Тип не разрешает менять код в списке и вместо контрола показывает значение. Метод `renderAdminListView` выводит его так же, как в режиме просмотра:

```php
<?php
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    public static function renderAdminListEdit(
        array $userField,
        ?array $additionalParameters
    ): string
    {
        return static::renderAdminListView($userField, $additionalParameters);
    }
}

$userField = [
    'USER_TYPE_ID' => 'string',
    'FIELD_NAME' => 'UF_DEMO_API_CODE',
    'MULTIPLE' => 'N',
];

echo DemoUnitType::getAdminListEditHTML($userField, [
    'NAME' => 'FIELDS[7][UF_DEMO_API_CODE]',
    'VALUE' => 'кг',
]);
```

Код выведет `кг`.

Описание поля в примере содержит тип `string`, чтобы код работал без регистрации типа `demo_unit`.

## Смотрите также

- [renderAdminListEdit](render-admin-list-edit.md)
- [getAdminListViewHtml](get-admin-list-view-html.md)
- [Вывести поле в административном списке](../../../../../cms-basics/userfields-main-rendering.md)
