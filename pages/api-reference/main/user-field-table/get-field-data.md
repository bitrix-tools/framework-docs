---
title: Получить описание поля с подписями UserFieldTable::getFieldData
description: Метод UserFieldTable::getFieldData возвращает описание пользовательского поля по идентификатору вместе с подписями на всех языках и вариантами списка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldTable::getFieldData` возвращает описание одного пользовательского поля вместе с подписями на всех языках. Для поля типа Список метод добавляет варианты выбора. Если подписи не нужны, прочитайте описание методом [getList](../orm/data/data-manager/get-list.md).

Сигнатура метода в классе `Bitrix\Main\UserFieldTable`:

```php
public static function getFieldData(int $id): ?array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int` | Задает идентификатор пользовательского поля |

## Возвращаемое значение

Метод возвращает массив или `null`, если поля с таким идентификатором нет. В массиве есть все [поля UserFieldTable](index.md#fields) и дополнительные ключи.

#|
|| Ключ | Описание ||
|| LANGUAGE_ID<br>`array` | Содержит коды языков, на которых есть подписи. Ключ и значение элемента совпадают ||
|| EDIT_FORM_LABEL<br>`array` | Содержит подписи в форме редактирования. Ключ — код языка ||
|| LIST_COLUMN_LABEL<br>`array` | Содержит заголовки колонки в списке. Ключ — код языка ||
|| LIST_FILTER_LABEL<br>`array` | Содержит подписи в фильтре списка. Ключ — код языка ||
|| ERROR_MESSAGE<br>`array` | Содержит тексты ошибки. Ключ — код языка ||
|| HELP_MESSAGE<br>`array` | Содержит подсказки. Ключ — код языка ||
|| ENUM<br>`array` | Содержит варианты выбора в порядке сортировки. Каждый вариант — массив с ключами `ID`, `USER_FIELD_ID`, `VALUE`, `DEF`, `SORT` и `XML_ID`. Ключ есть только у поля с типом `enumeration` ||
|#

## Особенности

- Если у поля нет подписей ни на одном языке, массивы подписей и массив `LANGUAGE_ID` содержат один элемент с пустым ключом и значением `null`. Читайте подпись по коду языка с оператором `??`.
- Если на языке есть подписи, но нужный текст не задали, его значение — `null`.

## Примеры

**Пример.** Код создает поле с подписями на двух языках, получает его описание и выводит подписи для формы. В конце код удаляет все поля объекта `DEMO_API_UNIT` и их значения:

```php
<?php
use Bitrix\Main\UserFieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$userTypeEntity = new CUserTypeEntity();

try
{
    $fieldId = $userTypeEntity->Add([
        'ENTITY_ID' => 'DEMO_API_UNIT',
        'FIELD_NAME' => 'UF_DEMO_API_CODE',
        'USER_TYPE_ID' => 'string',
        'EDIT_FORM_LABEL' => ['ru' => 'Код единицы', 'en' => 'Unit code'],
    ]);

    $field = UserFieldTable::getFieldData((int)$fieldId);

    echo $field['FIELD_NAME'] . "\n";
    echo ($field['EDIT_FORM_LABEL']['ru'] ?? 'нет подписи') . "\n";
    echo ($field['EDIT_FORM_LABEL']['en'] ?? 'нет подписи') . "\n";
    echo ($field['HELP_MESSAGE']['ru'] ?? 'нет подсказки');
}
finally
{
    $userTypeEntity->DropEntity('DEMO_API_UNIT');
}
```

Код выведет:

```text
UF_DEMO_API_CODE
Код единицы
Unit code
нет подсказки
```

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта. Так произойдет, например, со значением `user` и с пустой строкой.

{% endnote %}

## Смотрите также

- [UserFieldTable::getLabelsReference](get-labels-reference.md)
- [UserFieldTable::getLabelFields](get-label-fields.md)
- [Пользовательские поля](../../../cms-basics/userfields.md#read-field)
