---
title: Получить режим вывода Renderer::getMode
description: Метод Renderer::getMode возвращает значение свойства mode, которое записал конструктор или метод setMode.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::getMode` возвращает режим, записанный в свойство `mode`. Конструктор записывает его, если в дополнительных параметрах есть непустой ключ `mode`. Метод [setMode](set-mode.md) записывает значение в это же свойство.

Режим вывода метод не задает. [render](render.md) читает ключ `mode` из дополнительных параметров.

Сигнатура метода в классе `Bitrix\Main\UserField\Renderer`:

```php
public function getMode()
```

## Возвращаемое значение

Значение свойства `mode` — строка или массив. `null`, если конструктор не получил ключ `mode` и метод `setMode` не вызывали.

## Примеры

**Пример.** Код выводит режим для двух объектов: с ключом `mode` в конструкторе и без него:

```php
<?php
use Bitrix\Main\UserField\Renderer;
use Bitrix\Main\UserField\Types\BaseType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER_FIELD_MANAGER;

$entity = new CUserTypeEntity();
$fieldId = (int)$entity->Add([
    'ENTITY_ID' => 'USER',
    'FIELD_NAME' => 'UF_DEMO_RENDERER_GETMODE',
    'USER_TYPE_ID' => 'string',
]);

try
{
    $userFields = $USER_FIELD_MANAGER->GetUserFields('USER', 1);
    $userField = $userFields['UF_DEMO_RENDERER_GETMODE'];

    $withMode = new Renderer($userField, [
        'mode' => BaseType::MODE_VIEW,
    ]);

    $withoutMode = new Renderer($userField);

    echo var_export($withMode->getMode(), true) . PHP_EOL;
    echo var_export($withoutMode->getMode(), true);
}
finally
{
    $entity->Delete($fieldId);
}
```

Код выведет:

```text
'main.view'
NULL
```

## Смотрите также

- [setMode](set-mode.md)
- [render](render.md)
