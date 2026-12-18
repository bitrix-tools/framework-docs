---
title: Получить дополнительный параметр Renderer::getAdditionalParameter
description: Метод Renderer::getAdditionalParameter возвращает значение по ключу и null для пустых значений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::getAdditionalParameter` возвращает значение дополнительного параметра по ключу. Значение метод возвращает через сокращенную запись `?:`, поэтому вместо `0`, пустой строки, `false` и пустого массива получается `null`.

Записанное пустое значение и отсутствующий ключ метод не различает.

Сигнатура метода в классе `Bitrix\Main\UserField\Renderer`:

```php
public function getAdditionalParameter(string $param)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| param\* | `string` | Задает имя ключа в дополнительных параметрах |

## Возвращаемое значение

Значение ключа или `null`, если ключа нет или значение пустое.

## Примеры

**Пример.** Код записывает четыре пустых значения и выводит результат метода для каждого из них. Все четыре вызова возвращают `null`:

```php
<?php
use Bitrix\Main\UserField\Renderer;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER_FIELD_MANAGER;

$entity = new CUserTypeEntity();
$fieldId = (int)$entity->Add([
    'ENTITY_ID' => 'USER',
    'FIELD_NAME' => 'UF_DEMO_RENDERER_GETPARAM',
    'USER_TYPE_ID' => 'string',
]);

try
{
    $userFields = $USER_FIELD_MANAGER->GetUserFields('USER', 1);
    $renderer = new Renderer($userFields['UF_DEMO_RENDERER_GETPARAM']);

    $renderer->setAdditionalParameter('zero', 0);
    $renderer->setAdditionalParameter('empty', '');
    $renderer->setAdditionalParameter('flag', false);
    $renderer->setAdditionalParameter('list', []);

    foreach (['zero', 'empty', 'flag', 'list'] as $param)
    {
        echo var_export($renderer->getAdditionalParameter($param), true) . PHP_EOL;
    }
}
finally
{
    $entity->Delete($fieldId);
}
```

Код выведет:

```text
NULL
NULL
NULL
NULL
```

## Смотрите также

- [setAdditionalParameter](set-additional-parameter.md)
- [setAdditionalParameters](set-additional-parameters.md)
