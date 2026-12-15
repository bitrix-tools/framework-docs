---
title: Получить HTML контрола для административной формы BaseType::getEditFormHtml
description: Метод BaseType::getEditFormHtml вызывает renderEditForm и возвращает HTML контрола. Менеджер полей передает методу признак отправленной формы третьим аргументом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::getEditFormHtml` возвращает HTML контрола для формы записи в административном разделе. Для этого метод вызывает [renderEditForm](render-edit-form.md) с теми же аргументами.

Метод менеджера полей `$USER_FIELD_MANAGER->GetEditFormHTML` получает контрол через `getEditFormHtml`. Менеджер передает в вызов третий аргумент — признак того, что значение пришло из отправленной формы. Базовый метод не принимает этот аргумент и не передает его в `renderEditForm`.

Переопределите `getEditFormHtml`, если тип должен по-разному выводить сохраненное и отправленное значение. Например, так делает класс `DoubleType`. В остальных случаях переопределяйте `renderEditForm`.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function getEditFormHtml(array $userField, ?array $additionalParameters): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters\* | `array`, `null` | Задает дополнительные параметры компонента. Ключи описаны на странице `renderEditForm` |

Наследник может объявить необязательный параметр `$varsFromForm`. Менеджер передаст в него `true`, если форму отправили.

## Возвращаемое значение

Метод возвращает строку с HTML — результат `renderEditForm`.

## Примеры

**Пример.** После ошибки в форме тип показывает то значение, которое ввел пользователь. Стандартный шаблон строкового поля берет значение из описания поля, поэтому код переносит туда отправленное значение. Менеджер экранирует строку, и код возвращает исходные символы функцией `htmlspecialcharsback`:

```php
<?php
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    public static function getEditFormHtml(
        array $userField,
        ?array $additionalParameters,
        $varsFromForm = false
    ): string
    {
        if ($varsFromForm && is_string($additionalParameters['VALUE'] ?? null))
        {
            $userField['VALUE'] = htmlspecialcharsback($additionalParameters['VALUE']);
        }

        return parent::getEditFormHtml($userField, $additionalParameters);
    }
}

$userField = [
    'USER_TYPE_ID' => 'string',
    'FIELD_NAME' => 'UF_DEMO_API_CODE',
    'MULTIPLE' => 'N',
    'EDIT_IN_LIST' => 'Y',
    'VALUE' => 'кг',
];
$parameters = [
    'NAME' => 'UF_DEMO_API_CODE',
    'VALUE' => 'л',
];

foreach ([false, true] as $varsFromForm)
{
    $html = DemoUnitType::getEditFormHtml($userField, $parameters, $varsFromForm);

    preg_match('/value="([^"]*)"/', $html, $matches);

    echo $matches[1] . PHP_EOL;
}
```

Код выведет:

```text
кг
л
```

Описание поля в примере содержит тип `string`, чтобы код работал без регистрации типа `demo_unit`.

## Смотрите также

- [renderEditForm](render-edit-form.md)
- [Вывести поле в административной форме](../../../../../cms-basics/userfields-main-rendering.md)
