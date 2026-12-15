---
title: Получить HTML для просмотра BaseType::getPublicView
description: Метод BaseType::getPublicView вызывает renderView и возвращает HTML значения для публичной части. Менеджер полей вызывает renderView напрямую, без этого метода.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `BaseType::getPublicView` возвращает HTML для просмотра значения в публичной части. Для этого метод вызывает [renderView](render-view.md) с теми же аргументами. В новом коде вызывайте `renderView`.

{% note warning "" %}

Чтобы изменить вывод поля, переопределяйте `renderView`, а не `getPublicView`. Метод менеджера полей `$USER_FIELD_MANAGER->GetPublicView` вызывает функцию из ключа `VIEW_CALLBACK` описания типа, а там указан `renderView`.

{% endnote %}

Сигнатура метода в классе `Bitrix\Main\UserField\Types\BaseType`:

```php
public static function getPublicView(array $userField, ?array $additionalParameters = []): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает [описание поля](index.md#user-field) |
| additionalParameters | `array`, `null` | Задает дополнительные параметры компонента. Ключи описаны на странице `renderView`. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает строку с HTML — результат `renderView`.

## Примеры

**Пример.** Тип переопределяет `getPublicView`. Прямой вызов использует новую реализацию, а менеджер — нет:

```php
<?php
use Bitrix\Main\EventManager;
use Bitrix\Main\UserField\Types\StringType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends StringType
{
    public const USER_TYPE_ID = 'demo_unit';

    public static function getPublicView(array $userField, ?array $additionalParameters = []): string
    {
        return 'Единица: ' . parent::getPublicView($userField, $additionalParameters);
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
    'FIELD_NAME' => 'UF_DEMO_API_CODE',
    'MULTIPLE' => 'N',
    'VALUE' => 'кг',
];

$results = [
    DemoUnitType::getPublicView($userField),
    $USER_FIELD_MANAGER->GetPublicView($userField),
];

foreach ($results as $html)
{
    echo trim(preg_replace('/\s+/', ' ', strip_tags($html))) . PHP_EOL;
}
```

Код выведет:

```text
Единица: кг
кг
```

## Смотрите также

- [renderView](render-view.md)
- [getUserTypeDescription](get-user-type-description.md)
- [Заменить стандартную отрисовку](../../../../../cms-basics/userfields-main-rendering.md#replace-default-rendering)
