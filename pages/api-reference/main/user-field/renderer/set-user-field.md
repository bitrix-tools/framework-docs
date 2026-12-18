---
title: Заменить описание поля Renderer::setUserField
description: Метод Renderer::setUserField записывает описание поля в свойство userField и возвращает объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::setUserField` заменяет описание поля в объекте и возвращает объект, поэтому вызов можно продолжить в цепочке. [render](render.md) выводит поле по новому описанию.

Сигнатура метода в классе `Bitrix\Main\UserField\Renderer`:

```php
public function setUserField(array $userField): Renderer
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает новое описание поля в том же формате, что и конструктор |

## Возвращаемое значение

Тот же объект `Renderer`.

## Примеры

**Пример.** Код создает объект с описанием одного поля, затем заменяет описание и выводит значение нового поля:

```php
<?php
use Bitrix\Main\UserField\Renderer;
use Bitrix\Main\UserField\Types\BaseType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER_FIELD_MANAGER;

$entity = new CUserTypeEntity();
$fieldId = (int)$entity->Add([
    'ENTITY_ID' => 'USER',
    'FIELD_NAME' => 'UF_DEMO_RENDERER_SETFIELD',
    'USER_TYPE_ID' => 'string',
]);

try
{
    $userFields = $USER_FIELD_MANAGER->GetUserFields('USER', 1);
    $userField = $userFields['UF_DEMO_RENDERER_SETFIELD'];

    $renderer = new Renderer($userField, [
        'mode' => BaseType::MODE_VIEW,
    ]);

    $renderer->setUserField([
        'USER_TYPE_ID' => 'string',
        'FIELD_NAME' => 'UF_DEMO_RENDERER_OTHER',
        'MULTIPLE' => 'N',
        'VALUE' => 'kg',
    ]);

    echo trim(strip_tags($renderer->render()));
}
finally
{
    $entity->Delete($fieldId);
}
```

Код выведет:

```text
kg
```

## Смотрите также

- [getUserField](get-user-field.md)
- [render](render.md)
