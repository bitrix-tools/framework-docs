---
title: Вывести значение в административном списке BaseType::renderAdminListView
description: Метод BaseType::renderAdminListView возвращает HTML значения для ячейки административного списка. Подключает компонент типа в режиме main.admin_list_view_html.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::renderAdminListView` выводит значение поля в ячейке административного списка. Для этого метод подключает компонент типа в режиме `main.admin_list_view_html`.

Методы менеджера полей `AddUserField` и `getListView` вызывают [getAdminListViewHtml](get-admin-list-view-html.md), а тот — `renderAdminListView`. Метод `getListView` выводит значения и вне административного раздела, например в компоненте просмотра записи highload-блока.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function renderAdminListView(array $userField, ?array $additionalParameters): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters\* | `array`, `null` | Задает дополнительные параметры компонента |

В `additionalParameters` важны два ключа:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `VALUE` | `mixed` | Значение ячейки. Стандартные шаблоны выводят его и не читают `VALUE` из описания поля |
| `NAME` | `string` | Имя контрола вида `FIELDS[<ID записи>][<код поля>]`. Метод `AddUserField` передает этот ключ |

## Возвращаемое значение

Метод возвращает строку с HTML. Для пустого значения шаблон строкового поля выводит `&nbsp;`.

## Особенности

- Передавайте в `VALUE` строку без экранирования. Компонент сам экранирует символы `<`, `>` и `"`.
- Для множественного поля менеджер вызывает метод отдельно для каждого значения. Если тип объявляет метод `getAdminListViewHtmlMulty`, менеджер передает ему все значения сразу.

## Примеры

**Пример.** Тип хранит код единицы измерения, а в списке показывает название. Так же класс `EnumType` заменяет идентификатор варианта на его текст:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    private const NAMES = ['kg' => 'Килограмм', 'l' => 'Литр'];

    public static function renderAdminListView(
        array $userField,
        ?array $additionalParameters
    ): string
    {
        $code = $additionalParameters['VALUE'] ?? '';
        $additionalParameters['VALUE'] = self::NAMES[$code] ?? $code;

        return parent::renderAdminListView($userField, $additionalParameters);
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnUserTypeBuildList',
    [DemoUnitType::class, 'getUserTypeDescription']
);

global $USER_FIELD_MANAGER;

$userField = [
    'USER_TYPE_ID' => 'demo_unit',
    'USER_TYPE' => $USER_FIELD_MANAGER->GetUserType('demo_unit'),
    'FIELD_NAME' => 'UF_DEMO_API_CODE',
    'MULTIPLE' => 'N',
];

echo $USER_FIELD_MANAGER->getListView($userField, 'l');
```

Код выведет `Литр`.

## Смотрите также

- [getAdminListViewHtml](get-admin-list-view-html.md)
- [renderAdminListEdit](render-admin-list-edit.md)
- [Вывести поле в административном списке](../../../../../cms-basics/userfields-main-rendering.md)
