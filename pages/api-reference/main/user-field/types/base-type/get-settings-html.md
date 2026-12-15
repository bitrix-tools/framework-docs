---
title: Получить HTML настроек типа BaseType::getSettingsHtml
description: Метод BaseType::getSettingsHtml вызывает renderSettings и возвращает HTML настроек типа. Менеджер полей получает настройки через этот метод.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::getSettingsHtml` возвращает HTML с настройками типа для формы пользовательского поля. Для этого метод вызывает [renderSettings](render-settings.md) с теми же аргументами.

Метод менеджера полей `$USER_FIELD_MANAGER->GetSettingsHTML` получает настройки через `getSettingsHtml`.

Чтобы изменить форму настроек, переопределите `renderSettings`. Переопределяйте `getSettingsHtml`, если у типа нет настроек и компонент вызывать не нужно.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function getSettingsHtml($userField, ?array $additionalParameters, $varsFromForm): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array`, `false` | Задает [описание поля](index.md#user-field). Для нового поля — `false` |
| additionalParameters\* | `array`, `null` | Задает дополнительные параметры. Менеджер передает `['NAME' => 'SETTINGS']` |
| varsFromForm\* | `bool` | Задает источник значений. Со значением `true` стандартные шаблоны показывают настройки из отправленной формы |

Типы параметров `userField` и `varsFromForm` в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает строку с HTML — результат `renderSettings`.

## Примеры

**Пример.** У типа нет настроек, поэтому метод возвращает пустую строку. Так же устроен тип `EmployeeType` модуля `intranet`:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    public static function getSettingsHtml(
        $userField,
        ?array $additionalParameters,
        $varsFromForm
    ): string
    {
        return '';
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnUserTypeBuildList',
    [DemoUnitType::class, 'getUserTypeDescription']
);

global $USER_FIELD_MANAGER;

var_dump($USER_FIELD_MANAGER->GetSettingsHTML('demo_unit'));
```

Код выведет `string(0) ""`.

## Смотрите также

- [renderSettings](render-settings.md)
- [Отрисовать форму настроек поля](../../../../../cms-basics/userfields-main-rendering.md#settings-form)
