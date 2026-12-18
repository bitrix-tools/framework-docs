---
title: Заменить все дополнительные параметры Renderer::setAdditionalParameters
description: Метод Renderer::setAdditionalParameters заменяет массив дополнительных параметров целиком, принимает null и возвращает объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::setAdditionalParameters` заменяет все дополнительные параметры новым массивом и возвращает объект. Прежние ключи, включая `mode`, теряются. Конструктор вызывает метод при создании объекта.

Сигнатура метода в классе `Bitrix\Main\UserField\Renderer`:

```php
public function setAdditionalParameters(?array $additionalParameters): Renderer
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| additionalParameters\* | `array`, `null` | Задает новый набор дополнительных параметров. Со значением `null` объект остается без массива параметров |

## Возвращаемое значение

Тот же объект `Renderer`.

## Особенности

Значение `null` метод записывает в свойство `additionalParameters`. После этого вызов [render](render.md) завершается `TypeError`, потому что защищенный метод `getAdditionalParameters` объявляет возвращаемый тип `array` и не принимает `null`.

Новый массив заменяет прежний целиком. Если в нем нет ключа `mode`, поле выводится без режима.

## Примеры

**Пример.** Код создает объект в режиме просмотра, затем заменяет параметры пустым массивом. Ключ `mode` теряется, и поле выводится без режима, без экранирования:

```php
<?php
use Bitrix\Main\UserField\Renderer;
use Bitrix\Main\UserField\Types\BaseType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER_FIELD_MANAGER;

$entity = new CUserTypeEntity();
$fieldId = (int)$entity->Add([
    'ENTITY_ID' => 'USER',
    'FIELD_NAME' => 'UF_DEMO_RENDERER_SETPARAMS',
    'USER_TYPE_ID' => 'string',
]);

try
{
    $userFields = $USER_FIELD_MANAGER->GetUserFields('USER', 1);
    $userField = $userFields['UF_DEMO_RENDERER_SETPARAMS'];
    $userField['VALUE'] = '<b>kg</b>';

    $renderer = new Renderer($userField, [
        'mode' => BaseType::MODE_VIEW,
    ]);

    $renderer->setAdditionalParameters([]);

    echo trim($renderer->render());
}
finally
{
    $entity->Delete($fieldId);
}
```

Код выведет:

```text
<b>kg</b>
```

## Смотрите также

- [setAdditionalParameter](set-additional-parameter.md)
- [render](render.md)
