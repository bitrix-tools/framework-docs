---
title: UserFieldTable — ORM-класс описаний пользовательских полей
description: Класс Bitrix\Main\UserFieldTable читает через ORM описания пользовательских полей UF_* и их подписи, подключает поля к ORM-классам и готовит даты множественных полей к хранению.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UserFieldTable` — ORM-класс описаний пользовательских полей. Одна запись — одно поле `UF_*` с кодом объекта, типом, настройками и признаками. Класс не хранит значения полей.

Методы `getList`, `query` и другие методы выборки [DataManager](../orm/data/data-manager/index.md) читают описания. Подписи полей на разных языках хранит отдельный ORM-класс `Bitrix\Main\UserFieldLangTable`. Методы [getLabelsReference](get-labels-reference.md) и [getLabelsSelect](get-labels-select.md) добавляют подписи в выборку, а метод [getFieldData](get-field-data.md) возвращает описание одного поля сразу с подписями.

Чтобы создать, изменить или удалить поле, используйте методы `Add`, `Update` и `Delete` класса `CUserTypeEntity` из классического API. Методы `add`, `update` и `delete` класса `UserFieldTable` выбрасывают исключение. Подробнее — в статье [Пользовательские поля](../../../cms-basics/userfields.md).

Остальные методы подключают поля к ORM-классам и преобразуют значения множественных полей. ORM и менеджер пользовательских полей вызывают часть этих методов сами. Вызывайте эти методы в коде приложения, если собираете описание ORM-класса вручную.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getLabelsReference](get-labels-reference.md) | Возвращает связь с подписями поля для параметра `runtime` | |
| [getLabelFields](get-label-fields.md) | Возвращает имена полей с подписями | |
| [getLabelsSelect](get-labels-select.md) | Возвращает список подписей для параметра `select` | |
| [getFieldData](get-field-data.md) | Возвращает описание поля с подписями на всех языках | |
| [attachFields](attach-fields.md) | Подключает пользовательские поля к ORM-классу | |
| [setMultipleFieldSerialization](set-multiple-field-serialization.md) | Задает полю ORM формат хранения множественных значений | |
| [rewriteUtsReference](rewrite-uts-reference.md) | Переписывает условие связи для полей, которые хранятся в отдельной таблице | |
| [serializeMultipleDatetime](serialize-multiple-datetime.md) | Преобразует список дат со временем в строку | |
| [unserializeMultipleDatetime](unserialize-multiple-datetime.md) | Восстанавливает список дат со временем из строки | |
| [serializeMultipleDate](serialize-multiple-date.md) | Преобразует список дат в строку | |
| [unserializeMultipleDate](unserialize-multiple-date.md) | Восстанавливает список дат из строки | |

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `MULTIPLE_DATE_FORMAT` | `'Y-m-d'` | Формат, в котором хранятся даты множественного поля |
| `MULTIPLE_DATETIME_FORMAT` | `'Y-m-d H:i:s'` | Формат, в котором хранятся даты со временем множественного поля |

## Поля {#fields}

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор пользовательского поля, первичный ключ |
| `ENTITY_ID` | `StringField` | Код объекта, которому принадлежит поле, например `USER` |
| `FIELD_NAME` | `StringField` | Код поля с префиксом `UF_` |
| `USER_TYPE_ID` | `StringField` | Код типа данных, например `string` или `enumeration` |
| `XML_ID` | `StringField` | Внешний идентификатор поля |
| `SORT` | `IntegerField` | Сортировка поля |
| `MULTIPLE` | `BooleanField` | Признак множественного поля, значения `N` и `Y` |
| `MANDATORY` | `BooleanField` | Признак обязательного поля, значения `N` и `Y` |
| `SHOW_FILTER` | `BooleanField` | Способ показа в фильтре списка. `N` — не показывать, `I` — точное совпадение, `E` — поиск по маске, `S` — поиск по подстроке |
| `SHOW_IN_LIST` | `BooleanField` | Признак показа в списке, значения `N` и `Y` |
| `EDIT_IN_LIST` | `BooleanField` | Признак того, что пользователь может редактировать значение, значения `N` и `Y` |
| `IS_SEARCHABLE` | `BooleanField` | Признак того, что значения поля участвуют в поиске, значения `N` и `Y` |
| `SETTINGS` | `TextField` | Настройки поля. Методы `fetch` и `fetchAll` возвращают их массивом, состав ключей зависит от типа данных |

Карта полей описывает `SHOW_FILTER` как логическое поле со значениями `N` и `Y`, но класс `CUserTypeEntity` записывает в него и значения `I`, `E`, `S`. Читайте способ показа из массива, который возвращает `fetch`. Для значений `I`, `E` и `S` геттер `getShowFilter` объекта ORM возвращает `false`, как и для `N`.

Настройки из поля `SETTINGS` тоже читайте из массива, который возвращает `fetch`. При выборке через `fetchObject` и `fetchCollection` PHP выдает предупреждение, а геттер `getSettings` возвращает строку `Array` вместо настроек.

У класса нет постоянных связей с другими ORM-классами. Связь с подписями добавьте в запрос методом [getLabelsReference](get-labels-reference.md).

**Пример.** Код создает поле `UF_DEMO_API_CODE` у объекта `DEMO_API_UNIT`, находит его через `UserFieldTable` и выводит тип, признак множественности и размер поля ввода из настроек. В конце код удаляет все поля объекта и их значения:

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
        'SETTINGS' => ['SIZE' => 30],
    ]);

    $field = UserFieldTable::getList([
        'select' => ['USER_TYPE_ID', 'MULTIPLE', 'SETTINGS'],
        'filter' => [
            '=ENTITY_ID' => 'DEMO_API_UNIT',
            '=FIELD_NAME' => 'UF_DEMO_API_CODE',
        ],
    ])->fetch();

    echo $field['USER_TYPE_ID'] . ' ' . $field['MULTIPLE'] . ' ' . $field['SETTINGS']['SIZE'];
}
finally
{
    $userTypeEntity->DropEntity('DEMO_API_UNIT');
}
```

Код выведет `string N 30`.

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта. Так произойдет, например, со значением `user` и с пустой строкой.

{% endnote %}

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [add](../orm/data/data-manager/add.md) | Всегда выбрасывает `Bitrix\Main\NotImplementedException`. Создавайте поле методом `CUserTypeEntity::Add` |
| [update](../orm/data/data-manager/update.md) | Всегда выбрасывает `Bitrix\Main\NotImplementedException`. Изменяйте поле методом `CUserTypeEntity::Update` |
| [delete](../orm/data/data-manager/delete.md) | Всегда выбрасывает `Bitrix\Main\NotImplementedException`. Удаляйте поле методом `CUserTypeEntity::Delete` |

Методы `save` и `delete` объекта ORM вызывают методы из таблицы и тоже выбрасывают исключение.

{% note warning "" %}

Создавайте и изменяйте пользовательские поля только методами класса `CUserTypeEntity`. Не используйте для этого методы [addMulti](../orm/data/data-manager/add-multi.md) и [updateMulti](../orm/data/data-manager/update-multi.md) и метод `save` коллекции объектов ORM.

Класс `UserFieldTable` не переопределяет `addMulti` и `updateMulti`, поэтому они не выбрасывают исключение и меняют записи. Метод `save` коллекции вызывает эти же два метода. Метод `addMulti` добавляет только описание поля и не создает колонку для его значений.

{% endnote %}

### Унаследованные методы

Методы выборки `getList`, `getById`, `getByPrimary`, `getRow`, `getCount`, `query` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [Пользовательские поля](../../../cms-basics/userfields.md)
- [BaseType](../user-field/types/base-type/index.md)
- [DataManager::getUfId](../orm/data/data-manager/get-uf-id.md)
