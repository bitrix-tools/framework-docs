---
title: Вывести значение в публичной части BaseType::renderView
description: Метод BaseType::renderView возвращает HTML для просмотра значения пользовательского поля в публичной части. Подключает компонент типа в режиме main.view.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::renderView` выводит значение поля для просмотра в публичной части сайта. Для этого метод подключает компонент типа в режиме `main.view`.

Метод менеджера полей `$USER_FIELD_MANAGER->GetPublicView` вызывает `renderView` напрямую, без метода [getPublicView](get-public-view.md). Ссылка на `renderView` лежит в ключе `VIEW_CALLBACK` [описания типа](get-user-type-description.md). Чтобы изменить просмотр поля, переопределите `renderView`.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function renderView(array $userField, ?array $additionalParameters = []): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters | `array`, `null` | Задает дополнительные параметры компонента. По умолчанию — пустой массив |

Общие ключи `additionalParameters` описаны на странице [renderField](render-field.md). Метод заменяет значение ключа `mode` на `main.view`.

## Возвращаемое значение

Метод возвращает строку с HTML. Шаблон строкового поля экранирует значение и оборачивает его в `<span>`.

## Особенности

- У новой записи с `ENTITY_VALUE_ID` = `0` компонент выводит значение по умолчанию вместо `VALUE` из описания. Чтобы вывести `VALUE`, передайте `FORCE_USE_VALUE` со значением `Y`.
- Передавайте значение в ключе `VALUE` описания поля. Если передать строку в `additionalParameters['VALUE']`, компонент экранирует символы `<`, `>` и `"` дважды, и пользователь увидит `&lt;` вместо `<`.

## Примеры

**Пример.** Тип хранит код единицы измерения, а в публичной части показывает ее название. Менеджер находит класс типа и вызывает его метод `renderView`:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    private const NAMES = ['kg' => 'Килограмм', 'l' => 'Литр'];

    public static function renderView(array $userField, ?array $additionalParameters = []): string
    {
        $code = $userField['VALUE'];
        $userField['VALUE'] = self::NAMES[$code] ?? $code;

        return parent::renderView($userField, $additionalParameters);
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnUserTypeBuildList',
    [DemoUnitType::class, 'getUserTypeDescription']
);

global $USER_FIELD_MANAGER;

$html = $USER_FIELD_MANAGER->GetPublicView([
    'USER_TYPE_ID' => 'demo_unit',
    'FIELD_NAME' => 'UF_DEMO_API_CODE',
    'MULTIPLE' => 'N',
    'VALUE' => 'kg',
]);

echo trim(strip_tags($html));
```

Код выведет `Килограмм`.

## Смотрите также

- [renderEdit](render-edit.md)
- [renderText](render-text.md)
- [Вывести поле в публичной части](../../../../../cms-basics/userfields-main-rendering.md)
