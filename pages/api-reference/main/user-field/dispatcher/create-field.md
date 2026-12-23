---
title: Создать пользовательское поле Dispatcher::createField
description: Метод Dispatcher::createField проверяет подпись запроса и создает пользовательское поле вместе с вариантами списка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::createField` создает пользовательское поле. Сначала он проверяет описание поля и подпись запроса, затем записывает поле методом `add` класса `CUserTypeEntity`.

Если тип поля `enumeration`, метод создает еще и варианты списка из ключа `ENUM`.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function createField($fieldInfo)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldInfo\* | `array` | Задает описание поля. Набор ключей — в таблице ниже |

### Ключи массива fieldInfo

| Ключ | Описание |
| --- | --- |
| ENTITY_ID\*<br>`string` | Задает код объекта, которому принадлежит поле, например `USER` или `CRM_CONTACT` |
| FIELD\*<br>`string` | Задает код поля, например `UF_DEMO_CODE` |
| USER_TYPE_ID\*<br>`string` | Задает код типа поля, например `string` или `enumeration` |
| MULTIPLE\*<br>`string` | Задает признак множественного поля, `Y` или `N` |
| MANDATORY\*<br>`string` | Задает признак обязательного поля, `Y` или `N` |
| SIGNATURE\*<br>`string` | Задает подпись запроса. Ее возвращает [getCreateSignature](get-create-signature.md) |
| SETTINGS<br>`array` | Задает настройки типа поля |
| EDIT_FORM_LABEL<br>`string`, `array` | Задает подпись поля в форме редактирования. Строка сохраняется массивом с ключом языка |
| LIST_COLUMN_LABEL<br>`string`, `array` | Задает заголовок колонки в списке |
| LIST_FILTER_LABEL<br>`string`, `array` | Задает подпись поля в фильтре списка |
| ERROR_MESSAGE<br>`string`, `array` | Задает сообщение об ошибке проверки значения |
| HELP_MESSAGE<br>`string`, `array` | Задает подсказку к полю. Каждый текст в массиве обрезается до 250 символов |
| SHOW_FILTER<br>`string` | Задает видимость поля в фильтре списка |
| SHOW_IN_LIST<br>`string` | Задает видимость поля в списке |
| EDIT_IN_LIST<br>`string` | Задает возможность править значение в списке |
| IS_SEARCHABLE<br>`string` | Задает участие поля в поиске |
| CONTEXT_PARAMS<br>`array` | Задает параметры контекста поля |
| ENUM<br>`array` | Задает варианты списка для типа `enumeration`. Каждый вариант — массив с ключами `VALUE`, `XML_ID`, `DEF`, `SORT` |

## Возвращаемое значение

Метод возвращает `true`, если поле создано, и `false` в остальных случаях. Причины отказа метод записывает в коллекцию ошибок, их возвращает [getResult](get-result.md) в ключе `ERROR`.

## Особенности

- Поле типа `string_formatted` метод не создает. Он возвращает `false` и не пишет ошибку в коллекцию.
- Подпись метод проверяет по коду объекта `ENTITY_ID`. Одна подпись подходит для любого поля этого объекта.
- После создания поле сразу попадает в список обработки. Следующий вызов [getResult](get-result.md) вернет его HTML.
- Подсказку `HELP_MESSAGE`, переданную массивом, метод обрезает по каждому элементу до 250 символов. Строку метод сохраняет целиком.

## Примеры

**Пример.** Код создает строковое поле, получает его HTML и удаляет поле. В блоке `finally` метод `DropEntity` удаляет таблицы тестового объекта:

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
    'EDIT_FORM_LABEL' => 'Код единицы',
    'SIGNATURE' => $dispatcher->getCreateSignature(['ENTITY_ID' => $entityId]),
];

try
{
    $created = $dispatcher->createField($fieldInfo);

    $dispatcher->setView(new Display());
    $result = $dispatcher->getResult();
    $keys = array_keys($result['FIELD']);
}
finally
{
    $deleted = $dispatcher->deleteField($fieldInfo);

    $userTypeEntity = new \CUserTypeEntity();
    $userTypeEntity->DropEntity($entityId);
}

echo Json::encode([$created, $keys, $deleted]);
```

Код выведет `[true,["UF_DEMO_CODE"],true]`.

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта. Так произойдет, например, со значением `user` и с пустой строкой.

{% endnote %}

## Смотрите также

- [getCreateSignature](get-create-signature.md)
- [editField](edit-field.md)
- [deleteField](delete-field.md)
