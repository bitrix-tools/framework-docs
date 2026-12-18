---
title: Получить описание поля Renderer::getUserField
description: Метод Renderer::getUserField возвращает массив описания поля, который записал конструктор или метод setUserField.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::getUserField` возвращает описание поля, которое записал конструктор или метод [setUserField](set-user-field.md). [render](render.md) передает этот массив методу `renderField` менеджера полей.

Сигнатура метода в классе `Bitrix\Main\UserField\Renderer`:

```php
public function getUserField(): array
```

## Возвращаемое значение

Массив описания поля с ключами `USER_TYPE_ID`, `FIELD_NAME`, `MULTIPLE`, `VALUE` и другими ключами, которые вернул метод `GetUserFields` менеджера полей.

## Примеры

**Пример.** Код выводит код типа и имя поля из описания:

```php
<?php
use Bitrix\Main\UserField\Renderer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER_FIELD_MANAGER;

$entity = new CUserTypeEntity();
$fieldId = (int)$entity->Add([
    'ENTITY_ID' => 'USER',
    'FIELD_NAME' => 'UF_DEMO_RENDERER_GETFIELD',
    'USER_TYPE_ID' => 'string',
]);

try
{
    $userFields = $USER_FIELD_MANAGER->GetUserFields('USER', 1);
    $renderer = new Renderer($userFields['UF_DEMO_RENDERER_GETFIELD']);

    $userField = $renderer->getUserField();

    echo $userField['FIELD_NAME'] . PHP_EOL;
    echo $userField['USER_TYPE_ID'];
}
finally
{
    $entity->Delete($fieldId);
}
```

Код выведет:

```text
UF_DEMO_RENDERER_GETFIELD
string
```

## Смотрите также

- [setUserField](set-user-field.md)
- [render](render.md)
