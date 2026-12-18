---
title: Задать язык подписей полей Dispatcher::setLanguage
description: Метод Dispatcher::setLanguage задает код языка, с которым объект читает подписи полей и записывает новые подписи.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::setLanguage` задает код языка для подписей полей. Объект читает подписи полей на этом языке и записывает новые подписи с этим кодом.

По умолчанию объект работает с языком из константы `LANGUAGE_ID`.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function setLanguage($languageId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| languageId\* | `string` | Задает код языка, например `ru` или `en`. Тип в сигнатуре не объявлен |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод влияет на загрузку описаний полей. Объект передает код языка в `$USER_FIELD_MANAGER->GetUserFields` третьим аргументом.
- Подпись поля, которую код передает строкой, объект сохраняет массивом с ключом языка. Ключ берет значение из `languageId`.
- Результат обработки возвращает подпись строкой на языке объекта. Если у поля есть подписи на нескольких языках, меняется текст, а не набор ключей.

## Примеры

**Пример.** Код создает поле с подписями на двух языках и читает подпись сначала на английском, затем на русском. В конце код удаляет поле:

```php
<?php
use Bitrix\Main\UserField\Dispatcher;
use Bitrix\Main\UserField\Display;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entityId = 'DEMO_UF_DISPATCHER';
$dispatcher = new Dispatcher();
$dispatcher->setLanguage('en');

$fieldInfo = [
    'ENTITY_ID' => $entityId,
    'FIELD' => 'UF_DEMO_CODE',
    'USER_TYPE_ID' => 'string',
    'MULTIPLE' => 'N',
    'MANDATORY' => 'N',
    'EDIT_FORM_LABEL' => ['ru' => 'Код', 'en' => 'Unit code'],
    'SIGNATURE' => $dispatcher->getCreateSignature(['ENTITY_ID' => $entityId]),
];

try
{
    $dispatcher->createField($fieldInfo);

    $dispatcher->setView(new Display());
    $result = $dispatcher->getResult();
    $labelEn = $result['FIELD']['UF_DEMO_CODE']['FIELD']['EDIT_FORM_LABEL'];

    $second = new Dispatcher();
    $second->setLanguage('ru');
    $field = [
        'ENTITY_ID' => $entityId,
        'FIELD' => 'UF_DEMO_CODE',
    ];
    $field['SIGNATURE'] = $second->getSignature($field);
    $second->addField($field);

    $second->setView(new Display());
    $secondResult = $second->getResult();
    $labelRu = $secondResult['FIELD']['UF_DEMO_CODE']['FIELD']['EDIT_FORM_LABEL'];
}
finally
{
    $deleted = $dispatcher->deleteField($fieldInfo);
}

echo Json::encode([$labelEn, $labelRu, $deleted]);
```

Код выведет `["Unit code","Код",true]`.

## Смотрите также

- [createField](create-field.md)
- [getResult](get-result.md)
