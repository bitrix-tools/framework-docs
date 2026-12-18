---
title: Вывести поле в заданном режиме Renderer::render
description: Метод Renderer::render передает описание поля и дополнительные параметры методу renderField менеджера полей и возвращает HTML.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::render` выводит поле методом `renderField` менеджера полей. Описание поля метод берет из свойства объекта, дополнительные параметры — из массива, который записал конструктор или метод [setAdditionalParameters](set-additional-parameters.md). Режим вывода берется из ключа `mode` этого массива.

Менеджер полей вызывает метод `renderField` класса типа поля. Если у класса типа такого метода нет, менеджер возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\UserField\Renderer`:

```php
public function render(): ?string
```

## Возвращаемое значение

Строка с HTML, которую вернул метод `renderField` класса типа. `null`, если тип поля не зарегистрирован или у класса типа нет метода `renderField`.

## Особенности

Свойство `mode` метод не читает. Режим задают только ключом `mode` в дополнительных параметрах, поэтому вызов [setMode](set-mode.md) после конструктора вывод не меняет.

Без ключа `mode` тип на базе `BaseType` выводит поле шаблоном `.default`. Строковое поле в этом шаблоне попадает в HTML без экранирования. Другие типы выводят значение по-своему: например, целое число шаблон приводит к `int`.

Если метод [setAdditionalParameters](set-additional-parameters.md) получил `null`, вызов `render` завершается `TypeError`. Защищенный метод `getAdditionalParameters` объявляет возвращаемый тип `array` и не принимает `null`.

## Примеры

**Пример.** Код выводит одно и то же значение дважды: в режиме просмотра и без ключа `mode`. В режиме просмотра шаблон экранирует спецсимволы, без режима значение попадает в HTML как есть:

```php
<?php
use Bitrix\Main\UserField\Renderer;
use Bitrix\Main\UserField\Types\BaseType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER_FIELD_MANAGER;

$entity = new CUserTypeEntity();
$fieldId = (int)$entity->Add([
    'ENTITY_ID' => 'USER',
    'FIELD_NAME' => 'UF_DEMO_RENDERER_RENDER',
    'USER_TYPE_ID' => 'string',
]);

try
{
    $userFields = $USER_FIELD_MANAGER->GetUserFields('USER', 1);
    $userField = $userFields['UF_DEMO_RENDERER_RENDER'];
    $userField['VALUE'] = '<b>kg</b>';

    $viewRenderer = new Renderer($userField, [
        'mode' => BaseType::MODE_VIEW,
    ]);

    $plainRenderer = new Renderer($userField);

    echo trim(strip_tags($viewRenderer->render())) . PHP_EOL;
    echo trim($plainRenderer->render());
}
finally
{
    $entity->Delete($fieldId);
}
```

Код выведет:

```text
&lt;b&gt;kg&lt;/b&gt;
<b>kg</b>
```

## Смотрите также

- [Режимы вывода BaseType](../types/base-type/index.md#modes)
- [renderField BaseType](../types/base-type/render-field.md)
