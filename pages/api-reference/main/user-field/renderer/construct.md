---
title: Создать объект Renderer
description: Конструктор Renderer сохраняет описание поля и дополнительные параметры и записывает режим из ключа mode в свойство mode.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Renderer::__construct` создает объект с описанием пользовательского поля и дополнительными параметрами вывода. Он вызывает [setUserField](set-user-field.md) и [setAdditionalParameters](set-additional-parameters.md), затем проверяет ключ `mode`. Если ключ содержит непустое значение, конструктор вызывает [setMode](set-mode.md).

Режим вывода объект берет из дополнительных параметров при вызове [render](render.md), а не из свойства `mode`. Значение свойства на вывод не влияет.

Сигнатура метода в классе `Bitrix\Main\UserField\Renderer`:

```php
public function __construct(array $userField, ?array $additionalParameters = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userField\* | `array` | Задает описание поля, которое вернул метод `GetUserFields` менеджера полей |
| additionalParameters | `array`, `null` | Задает дополнительные параметры вывода. По умолчанию — пустой массив |

## Возвращаемое значение

Конструктор ничего не возвращает.

## Особенности

Ключ `mode` конструктор читает методом [getAdditionalParameter](get-additional-parameter.md). Метод возвращает `null` для пустой строки, `0`, `false` и пустого массива, поэтому такие значения режим не задают.

## Примеры

**Пример.** Код создает временное строковое поле у объекта `USER`, получает его описание и выводит значение в режиме просмотра. Режим передается ключом `mode` в конструктор. В конце код удаляет поле:

```php
<?php
use Bitrix\Main\UserField\Renderer;
use Bitrix\Main\UserField\Types\BaseType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER_FIELD_MANAGER;

$entity = new CUserTypeEntity();
$fieldId = (int)$entity->Add([
    'ENTITY_ID' => 'USER',
    'FIELD_NAME' => 'UF_DEMO_RENDERER_CTOR',
    'USER_TYPE_ID' => 'string',
]);

try
{
    $userFields = $USER_FIELD_MANAGER->GetUserFields('USER', 1);
    $userField = $userFields['UF_DEMO_RENDERER_CTOR'];
    $userField['VALUE'] = '<b>kg</b>';

    $renderer = new Renderer($userField, [
        'mode' => BaseType::MODE_VIEW,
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
&lt;b&gt;kg&lt;/b&gt;
```

## Смотрите также

- [Режимы вывода BaseType](../types/base-type/index.md#modes)
- [render](render.md)
