---
title: Изменить пользовательское поле Dispatcher::editField
description: Метод Dispatcher::editField проверяет подпись запроса и обновляет описание пользовательского поля, сохраняя его тип.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::editField` обновляет описание пользовательского поля. Он проверяет подпись запроса, обновляет переданные ключи и добавляет поле к обработке.

Тип поля метод не меняет. Он берет код типа из сохраненного описания и записывает в обновляемое.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function editField($fieldInfo)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldInfo\* | `array` | Задает описание поля. Набор ключей — в таблице ниже |

### Ключи массива fieldInfo

| Ключ | Описание |
| --- | --- |
| ENTITY_ID\*<br>`string` | Задает код объекта, которому принадлежит поле |
| FIELD\*<br>`string` | Задает код поля |
| SIGNATURE\*<br>`string` | Задает подпись запроса. Ее возвращает [getCreateSignature](get-create-signature.md) |
| MANDATORY<br>`string` | Задает новый признак обязательного поля |
| SHOW_FILTER<br>`string` | Задает новую видимость поля в фильтре списка |
| SHOW_IN_LIST<br>`string` | Задает новую видимость поля в списке |
| EDIT_IN_LIST<br>`string` | Задает новую возможность править значение в списке |
| IS_SEARCHABLE<br>`string` | Задает новое участие поля в поиске |
| EDIT_FORM_LABEL<br>`string`, `array` | Задает новую подпись поля в форме редактирования |
| LIST_COLUMN_LABEL<br>`string`, `array` | Задает новый заголовок колонки в списке |
| LIST_FILTER_LABEL<br>`string`, `array` | Задает новую подпись поля в фильтре списка |
| ERROR_MESSAGE<br>`string`, `array` | Задает новое сообщение об ошибке проверки значения |
| HELP_MESSAGE<br>`string`, `array` | Задает новую подсказку к полю. Каждый текст в массиве обрезается до 250 символов |
| SETTINGS<br>`array` | Задает настройки типа поля. Метод дополняет ими сохраненные настройки |
| ENUM<br>`array` | Задает варианты списка для типа `enumeration` |
| ENTITY_VALUE_ID<br>`int` | Задает идентификатор записи для вывода значения |
| VALUE<br>`mixed` | Задает значение для вывода |
| CONTEXT<br>`array` | Задает контекст поля |
| ADDITIONAL<br>`array` | Задает дополнительные параметры вывода |

## Возвращаемое значение

Метод возвращает `true`, если запрос прошел проверку и поле обновлено. Метод возвращает `false`, если описание не прошло проверку или подпись неверна.

Метод возвращает `true` и тогда, когда поля с таким кодом нет. В этом случае он ничего не обновляет.

## Особенности

- Обновляются только те ключи, которые есть в переданном массиве. Остальные настройки поля остаются прежними.
- Ошибку записи в базу данных метод не возвращает вызывающему коду. Текст ошибки остается в коллекции ошибок и попадает в результат обработки.
- Настройки `SETTINGS` метод сливает с сохраненными. Ключи из запроса заменяют одноименные сохраненные ключи.
- Варианты списка для типа `enumeration` метод сверяет с сохраненными. Новые варианты он добавляет, отсутствующие в запросе помечает удаленными.
- После обновления поле попадает в список обработки. Следующий вызов [getResult](get-result.md) вернет его HTML.

## Примеры

**Пример.** Код создает поле, меняет его подпись и выводит новую подпись из результата обработки. В блоке `finally` код удаляет поле, а метод `DropEntity` — таблицы тестового объекта:

```php
<?php
use Bitrix\Main\UserField\Dispatcher;
use Bitrix\Main\UserField\Display;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entityId = 'DEMO_UF_DISPATCHER';
$dispatcher = new Dispatcher();

$fieldInfo = [
    'ENTITY_ID' => $entityId,
    'FIELD' => 'UF_DEMO_CODE',
    'USER_TYPE_ID' => 'string',
    'MULTIPLE' => 'N',
    'MANDATORY' => 'N',
    'EDIT_FORM_LABEL' => 'Код',
    'SIGNATURE' => $dispatcher->getCreateSignature(['ENTITY_ID' => $entityId]),
];

try
{
    $dispatcher->createField($fieldInfo);

    $fieldInfo['EDIT_FORM_LABEL'] = 'Код единицы';
    $updated = $dispatcher->editField($fieldInfo);

    $dispatcher->setView(new Display());
    $result = $dispatcher->getResult();
    $label = $result['FIELD']['UF_DEMO_CODE']['FIELD']['EDIT_FORM_LABEL'];
}
finally
{
    $deleted = $dispatcher->deleteField($fieldInfo);

    $userTypeEntity = new \CUserTypeEntity();
    $userTypeEntity->DropEntity($entityId);
}

echo Json::encode([$updated, $label, $deleted]);
```

Код выведет `[true,"Код единицы",true]`.

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта. Так произойдет, например, со значением `user` и с пустой строкой.

{% endnote %}

## Смотрите также

- [createField](create-field.md)
- [deleteField](delete-field.md)
- [getSignature](get-signature.md)
