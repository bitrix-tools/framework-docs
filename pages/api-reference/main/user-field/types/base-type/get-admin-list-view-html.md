---
title: Получить HTML значения для административного списка BaseType::getAdminListViewHtml
description: Метод BaseType::getAdminListViewHtml вызывает renderAdminListView и возвращает HTML одного значения для ячейки списка. Менеджер соединяет значения множественного поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::getAdminListViewHtml` возвращает HTML значения для ячейки административного списка. Для этого метод вызывает [renderAdminListView](render-admin-list-view.md) с теми же аргументами.

Методы менеджера полей `AddUserField` и `getListView` получают значение через `getAdminListViewHtml`.

Чтобы изменить вывод одного значения, переопределите `renderAdminListView`. Чтобы изменить вывод всего множественного поля, объявите в типе статический метод `getAdminListViewHtmlMulty`.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function getAdminListViewHtml(array $userField, ?array $additionalParameters)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters\* | `array`, `null` | Задает дополнительные параметры компонента. Ключи описаны на странице `renderAdminListView` |

## Возвращаемое значение

Метод возвращает строку с HTML — результат `renderAdminListView`. Сигнатура PHP не объявляет тип результата.

## Особенности

- Для множественного поля менеджер вызывает `getAdminListViewHtml` для каждого значения и соединяет результаты строкой ` / `.
- Метод `getAdminListViewHtmlMulty` принимает те же два аргумента. В ключе `VALUE` менеджер передает массив всех значений.
- Экранируйте каждое значение, если `getAdminListViewHtmlMulty` собирает HTML сам. Метод `AddUserField` передает типам на базе `BaseType` значение без экранирования, а `getListView` — уже экранированное. Чтобы не экранировать второй раз, вызывайте `htmlspecialcharsbx($value, ENT_COMPAT, false)`.
- Метод `getListView` экранирует значение перед вызовом, а затем компонент экранирует его еще раз. В результате значение `<kg>` в ячейке выглядит как `&lt;kg&gt;`.

## Примеры

**Пример.** Менеджер выводит множественное поле сначала стандартным типом, а затем типом, который собирает значения в одну строку:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    public static function getAdminListViewHtmlMulty(
        array $userField,
        ?array $additionalParameters
    ): string
    {
        $units = [];

        foreach ($additionalParameters['VALUE'] as $value)
        {
            $units[] = static::renderAdminListView($userField, ['VALUE' => $value]);
        }

        return 'Единицы: ' . implode(', ', $units);
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnUserTypeBuildList',
    [DemoUnitType::class, 'getUserTypeDescription']
);

global $USER_FIELD_MANAGER;

foreach (['string', 'demo_unit'] as $typeId)
{
    $userField = [
        'USER_TYPE_ID' => $typeId,
        'USER_TYPE' => $USER_FIELD_MANAGER->GetUserType($typeId),
        'FIELD_NAME' => 'UF_DEMO_API_CODE',
        'MULTIPLE' => 'Y',
    ];

    echo $USER_FIELD_MANAGER->getListView($userField, ['кг', 'л']) . PHP_EOL;
}
```

Код выведет:

```text
кг / л
Единицы: кг, л
```

## Смотрите также

- [renderAdminListView](render-admin-list-view.md)
- [Вывести поле в административном списке](../../../../../cms-basics/userfields-main-rendering.md)
