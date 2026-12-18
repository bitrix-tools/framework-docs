---
title: Записать режим в свойство Renderer::setMode
description: Метод Renderer::setMode записывает режим в свойство mode и возвращает объект. На вывод поля метод не влияет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::setMode` записывает значение в свойство `mode` и возвращает объект, поэтому вызов можно продолжить в цепочке. Режим вывода метод не меняет. [render](render.md) берет режим из ключа `mode` дополнительных параметров.

Чтобы изменить режим вывода, передайте ключ `mode` в конструктор или в метод [setAdditionalParameter](set-additional-parameter.md).

Сигнатура метода в классе `Bitrix\Main\UserField\Renderer`:

```php
public function setMode($mode): Renderer
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| mode\* | `string`, `array` | Задает значение свойства `mode`. Метод значение не проверяет |

## Возвращаемое значение

Тот же объект `Renderer`.

## Особенности

Вывод поля после вызова не меняется. Метод изменяет только свойство `mode`, а в дополнительные параметры значение не записывает.

## Примеры

**Пример.** Код выводит поле без режима, затем записывает режим методом `setMode` и выводит поле снова. Вывод не меняется, хотя метод `getMode` возвращает новое значение:

```php
<?php
use Bitrix\Main\UserField\Renderer;
use Bitrix\Main\UserField\Types\BaseType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER_FIELD_MANAGER;

$entity = new CUserTypeEntity();
$fieldId = (int)$entity->Add([
    'ENTITY_ID' => 'USER',
    'FIELD_NAME' => 'UF_DEMO_RENDERER_SETMODE',
    'USER_TYPE_ID' => 'string',
]);

try
{
    $userFields = $USER_FIELD_MANAGER->GetUserFields('USER', 1);
    $userField = $userFields['UF_DEMO_RENDERER_SETMODE'];
    $userField['VALUE'] = '<b>kg</b>';

    $renderer = new Renderer($userField);

    echo trim($renderer->render()) . PHP_EOL;

    $renderer->setMode(BaseType::MODE_VIEW);

    echo var_export($renderer->getMode(), true) . PHP_EOL;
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
'main.view'
<b>kg</b>
```

## Смотрите также

- [getMode](get-mode.md)
- [setAdditionalParameter](set-additional-parameter.md)
