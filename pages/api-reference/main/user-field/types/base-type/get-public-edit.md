---
title: Получить HTML контрола для публичной формы BaseType::getPublicEdit
description: Метод BaseType::getPublicEdit вызывает renderEdit и возвращает HTML контрола. Чтобы менеджер полей вызывал этот метод, тип указывает его в ключе EDIT_CALLBACK.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::getPublicEdit` возвращает HTML контрола для публичной формы. Для этого метод вызывает [renderEdit](render-edit.md) с теми же аргументами. В новом коде вызывайте и переопределяйте `renderEdit`.

Метод менеджера полей `$USER_FIELD_MANAGER->GetPublicEdit` вызывает функцию из ключа `EDIT_CALLBACK` описания типа. По умолчанию там `renderEdit`, поэтому менеджер не использует переопределенный `getPublicEdit`. Если контрол уже выводит метод `getPublicEdit` вашего типа, укажите его в `EDIT_CALLBACK`.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function getPublicEdit(array $userField, ?array $additionalParameters = []): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters | `array`, `null` | Задает дополнительные параметры компонента. Ключи описаны на странице `renderEdit`. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает строку с HTML — результат `renderEdit`.

## Примеры

**Пример.** Тип выводит свой список единиц в методе `getPublicEdit` и указывает этот метод в `EDIT_CALLBACK`. Ключ из `getDescription` заменяет функцию, которую задал `BaseType`:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\Text\HtmlFilter;
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    public static function getDescription(): array
    {
        return [
            'DESCRIPTION' => 'Единица измерения',
            'BASE_TYPE' => CUserTypeManager::BASE_TYPE_STRING,
            'EDIT_CALLBACK' => [static::class, 'getPublicEdit'],
        ];
    }

    public static function getPublicEdit(array $userField, ?array $additionalParameters = []): string
    {
        $name = HtmlFilter::encode($additionalParameters['NAME'] ?? $userField['FIELD_NAME']);
        $options = '';

        foreach (['кг', 'л'] as $code)
        {
            $selected = $code === $userField['VALUE'] ? ' selected' : '';
            $options .= '<option' . $selected . '>' . $code . '</option>';
        }

        return '<select name="' . $name . '">' . $options . '</select>';
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnUserTypeBuildList',
    [DemoUnitType::class, 'getUserTypeDescription']
);

global $USER_FIELD_MANAGER;

echo $USER_FIELD_MANAGER->GetPublicEdit([
    'USER_TYPE_ID' => 'demo_unit',
    'FIELD_NAME' => 'UF_DEMO_API_CODE',
    'MULTIPLE' => 'N',
    'VALUE' => 'л',
]);
```

Код выведет:

```html
<select name="UF_DEMO_API_CODE"><option>кг</option><option selected>л</option></select>
```

## Смотрите также

- [renderEdit](render-edit.md)
- [getUserTypeDescription](get-user-type-description.md)
- [Заменить стандартную отрисовку](../../../../../cms-basics/userfields-main-rendering.md#replace-default-rendering)
