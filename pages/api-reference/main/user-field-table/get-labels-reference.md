---
title: Получить связь с подписями поля UserFieldTable::getLabelsReference
description: Метод UserFieldTable::getLabelsReference возвращает поле связи, которое добавляет в выборку подписи пользовательского поля на одном или на всех языках.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldTable::getLabelsReference` возвращает поле связи между описанием пользовательского поля и его подписями. Передайте это поле в параметр `runtime` метода [getList](../orm/data/data-manager/get-list.md), а список подписей для `select` получите методом [getLabelsSelect](get-labels-select.md).

Сигнатура метода в классе `Bitrix\Main\UserFieldTable`:

```php
public static function getLabelsReference(?string $referenceName = null, ?string $languageId = null): ORM\Fields\Relations\Reference
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| referenceName | `string`, `null` | Задает имя связи. По умолчанию — `null`. Для `null` и пустой строки метод берет имя `LABELS` |
| languageId | `string`, `null` | Задает код языка подписей, например `ru`. По умолчанию — `null`. Для `null` и пустой строки выборка возвращает подписи на всех языках |

## Возвращаемое значение

Метод возвращает объект [Reference](../orm/fields/relations/reference/index.md) — связь с ORM-классом `Bitrix\Main\UserFieldLangTable` по идентификатору пользовательского поля.

## Особенности

- Без кода языка выборка возвращает отдельную строку для каждого языка подписей. Поле с подписями на двух языках выборка вернет двумя строками. Дополнительные строки влияют на `limit` и постраничную навигацию.
- Связь использует соединение `LEFT JOIN`. Если подписей на выбранном языке нет, выборка возвращает описание поля, а в подписях — `null`.
- Имя связи в `getLabelsReference` и `getLabelsSelect` должно совпадать.

## Примеры

**Пример.** Код создает поле с подписями на двух языках и читает подпись для формы на русском языке. В конце код удаляет все поля объекта `DEMO_API_UNIT` и их значения:

```php
<?php
use Bitrix\Main\UserFieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$userTypeEntity = new CUserTypeEntity();

try
{
    $userTypeEntity->Add([
        'ENTITY_ID' => 'DEMO_API_UNIT',
        'FIELD_NAME' => 'UF_DEMO_API_CODE',
        'USER_TYPE_ID' => 'string',
        'EDIT_FORM_LABEL' => ['ru' => 'Код единицы', 'en' => 'Unit code'],
    ]);

    $rows = UserFieldTable::getList([
        'select' => array_merge(['FIELD_NAME'], UserFieldTable::getLabelsSelect()),
        'filter' => ['=ENTITY_ID' => 'DEMO_API_UNIT'],
        'runtime' => [
            UserFieldTable::getLabelsReference('LABELS', 'ru'),
        ],
    ])->fetchAll();

    foreach ($rows as $row)
    {
        echo $row['FIELD_NAME'] . ' ' . $row['LANGUAGE_ID'] . ' ' . $row['EDIT_FORM_LABEL'];
    }
}
finally
{
    $userTypeEntity->DropEntity('DEMO_API_UNIT');
}
```

Код выведет `UF_DEMO_API_CODE ru Код единицы`.

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта. Так произойдет, например, со значением `user` и с пустой строкой.

{% endnote %}

## Смотрите также

- [UserFieldTable::getLabelsSelect](get-labels-select.md)
- [UserFieldTable::getFieldData](get-field-data.md)
