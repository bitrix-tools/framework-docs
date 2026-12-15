---
title: Вывести настройки типа BaseType::renderSettings
description: Метод BaseType::renderSettings возвращает HTML с настройками типа для формы создания и изменения пользовательского поля. Подключает компонент в режиме main.admin_settings.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::renderSettings` выводит настройки, которые есть только у этого типа, например размер поля ввода или значение по умолчанию. Для этого метод подключает компонент типа в режиме `main.admin_settings`.

Метод менеджера полей `$USER_FIELD_MANAGER->GetSettingsHTML` вызывает [getSettingsHtml](get-settings-html.md), а тот — `renderSettings`. Ядро вставляет результат в форму создания и изменения поля в административном разделе.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function renderSettings($userField, ?array $additionalParameters, $varsFromForm): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array`, `false` | Задает [описание поля](index.md#user-field). Для нового поля — `false` |
| additionalParameters\* | `array`, `null` | Задает дополнительные параметры. Менеджер передает в ключе `NAME` имя массива настроек — `SETTINGS` |
| varsFromForm\* | `bool` | Задает источник значений. Со значением `true` стандартные шаблоны показывают настройки из отправленной формы |

Типы параметров `userField` и `varsFromForm` в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает строку с HTML. Форма ожидает строки таблицы `<tr>` из двух ячеек — подписи и контрола.

## Особенности

- Имя контрола настройки — `SETTINGS[<ключ>]`. Метод `prepareSettings` типа должен вернуть этот ключ, иначе ядро не сохранит настройку.
- Метод передает значение `$varsFromForm` компоненту в ключе `bVarsFromForm`.
- Для нового поля ядро не вызывает `prepareSettings` перед выводом. Учитывайте в своем коде, что `$userField` может быть равен `false`.

## Примеры

**Пример.** Тип добавляет к настройкам строкового поля свою — код единицы измерения. Код выводит имена всех настроек в форме нового поля:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\Text\HtmlFilter;
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    public static function prepareSettings(array $userField): array
    {
        $settings = parent::prepareSettings($userField);
        $settings['UNIT'] = (string)($userField['SETTINGS']['UNIT'] ?? 'kg');

        return $settings;
    }

    public static function renderSettings(
        $userField,
        ?array $additionalParameters,
        $varsFromForm
    ): string
    {
        $html = parent::renderSettings($userField, $additionalParameters, $varsFromForm);

        $name = HtmlFilter::encode($additionalParameters['NAME'] . '[UNIT]');
        $unit = is_array($userField) ? ($userField['SETTINGS']['UNIT'] ?? 'kg') : 'kg';

        return $html
            . '<tr><td>Единица измерения:</td><td>'
            . '<input type="text" name="' . $name . '" value="' . HtmlFilter::encode($unit) . '">'
            . '</td></tr>'
        ;
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnUserTypeBuildList',
    [DemoUnitType::class, 'getUserTypeDescription']
);

global $USER_FIELD_MANAGER;

$html = $USER_FIELD_MANAGER->GetSettingsHTML('demo_unit');

preg_match_all('/name="SETTINGS\[(\w+)\]"/', $html, $matches);

echo implode(', ', $matches[1]);
```

Код выведет `DEFAULT_VALUE, SIZE, ROWS, MIN_LENGTH, MAX_LENGTH, REGEXP, UNIT`.

## Смотрите также

- [getSettingsHtml](get-settings-html.md)
- [Необязательные методы типа](index.md#optional-methods)
- [Отрисовать форму настроек поля](../../../../../cms-basics/userfields-main-rendering.md#settings-form)
