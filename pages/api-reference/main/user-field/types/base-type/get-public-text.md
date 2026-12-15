---
title: Получить текст значения BaseType::getPublicText
description: Метод BaseType::getPublicText вызывает renderText и возвращает значение пользовательского поля без разметки. Менеджер полей получает текст через этот метод.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::getPublicText` возвращает значение поля текстом, без тегов оформления. Для этого метод вызывает [renderText](render-text.md) с тем же аргументом.

Метод менеджера полей `$USER_FIELD_MANAGER->getPublicText` получает текст через метод `getPublicText` типа.

Если текст проще собрать в PHP, чем в шаблоне, переопределите `renderText`. Новый текст вернут и `renderText`, и `getPublicText`, а папка шаблона `main.public_text` компоненту не понадобится.

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function getPublicText(array $userField): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field). Значение — в ключе `VALUE` |

## Возвращаемое значение

Метод возвращает строку — результат `renderText`.

## Особенности

Экранируйте текст, если собираете его в своем типе. Большинство стандартных типов, например `StringType`, `EnumType` и `FileType`, возвращают экранированный текст. Типы `date`, `datetime` и `boolean` не экранируют текст.

## Примеры

**Пример.** Тип хранит коды единиц, а текстом возвращает их названия:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\Text\HtmlFilter;
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    private const NAMES = ['kg' => 'Килограмм', 'l' => 'Литр'];

    public static function renderText(array $userField): string
    {
        $names = [];

        foreach ((array)$userField['VALUE'] as $code)
        {
            $names[] = self::NAMES[$code] ?? $code;
        }

        return HtmlFilter::encode(implode(', ', $names));
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnUserTypeBuildList',
    [DemoUnitType::class, 'getUserTypeDescription']
);

global $USER_FIELD_MANAGER;

echo $USER_FIELD_MANAGER->getPublicText([
    'USER_TYPE_ID' => 'demo_unit',
    'FIELD_NAME' => 'UF_DEMO_API_CODE',
    'MULTIPLE' => 'Y',
    'VALUE' => ['kg', 'l'],
]);
```

Код выведет `Килограмм, Литр`.

## Смотрите также

- [renderText](render-text.md)
- [Вывести поле в публичной части](../../../../../cms-basics/userfields-main-rendering.md)
