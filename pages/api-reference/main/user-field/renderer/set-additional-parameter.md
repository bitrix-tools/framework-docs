---
title: Записать дополнительный параметр Renderer::setAdditionalParameter
description: Метод Renderer::setAdditionalParameter записывает значение по ключу в дополнительные параметры и возвращает объект. С третьим аргументом true значение попадает еще в одно свойство.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::setAdditionalParameter` записывает значение в дополнительные параметры по ключу и возвращает объект, поэтому вызов можно продолжить в цепочке. [render](render.md) передает эти параметры методу `renderField` менеджера полей, поэтому ключ `mode` здесь меняет и режим вывода.

Сигнатура метода в классе `Bitrix\Main\UserField\Renderer`:

```php
public function setAdditionalParameter(string $param, $value, ?bool $storeAsDefault = false): Renderer
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| param\* | `string` | Задает имя ключа в дополнительных параметрах |
| value\* | `string`, `array`, `int` | Задает значение ключа. Метод принимает также `bool`, `null` и другие типы |
| storeAsDefault | `bool`, `null` | Со значением `true` метод дополнительно записывает значение в свойство `defaultAdditionalParameters`. По умолчанию — `false` |

## Возвращаемое значение

Тот же объект `Renderer`.

## Особенности

Аргумент `storeAsDefault` на вывод не влияет. Свойство `defaultAdditionalParameters` класс только записывает и нигде не читает, в том числе в методе [render](render.md).

## Примеры

**Пример.** Код создает объект без режима, записывает режим методом `setAdditionalParameter` и выводит поле. В режиме просмотра шаблон экранирует спецсимволы:

```php
<?php
use Bitrix\Main\UserField\Renderer;
use Bitrix\Main\UserField\Types\BaseType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER_FIELD_MANAGER;

$entity = new CUserTypeEntity();
$fieldId = (int)$entity->Add([
    'ENTITY_ID' => 'USER',
    'FIELD_NAME' => 'UF_DEMO_RENDERER_SETPARAM',
    'USER_TYPE_ID' => 'string',
]);

try
{
    $userFields = $USER_FIELD_MANAGER->GetUserFields('USER', 1);
    $userField = $userFields['UF_DEMO_RENDERER_SETPARAM'];
    $userField['VALUE'] = '<b>kg</b>';

    $renderer = new Renderer($userField);
    $renderer->setAdditionalParameter('mode', BaseType::MODE_VIEW);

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

- [getAdditionalParameter](get-additional-parameter.md)
- [setAdditionalParameters](set-additional-parameters.md)
