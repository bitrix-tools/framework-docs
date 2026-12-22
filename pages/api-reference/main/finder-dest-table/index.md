---
title: FinderDestTable — ORM-класс последних выбранных получателей
description: Класс Bitrix\Main\FinderDestTable записывает и читает через ORM получателей, которых пользователь недавно выбирал в диалоге выбора, в формате кодов вида U1, SG3 или DR5.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `FinderDestTable` — ORM-класс последних выбранных получателей. Одна запись — один элемент, который пользователь выбрал в одном контексте, например пользователь, группа или отдел. Класс работает с той же таблицей, что и его базовый класс [Bitrix\Main\UI\EntitySelector\EntityUsageTable](../ui/entity-selector/entity-usage-table/index.md). В эту таблицу диалог выбора [ui.entity-selector](../../../ui/entity-selector/index.md) сохраняет недавние элементы.

Класс `EntityUsageTable` описывает элемент парой «тип элемента и идентификатор». Класс `FinderDestTable` работает с кодами получателей, например `U1`, `SG3` или `DR5`. Такие коды используют модули и старый диалог выбора `main.ui.selector`. Метод `merge` принимает такой код, а вычисляемые поля `CODE` и `CODE_TYPE` собирают код обратно при выборке.

Методы `getList`, `query` и другие методы выборки [DataManager](../orm/data/data-manager/index.md) читают записи, например последних получателей пользователя в одном контексте. Собственные методы класса отбирают коды получателей из кодов прав доступа, находят среди получателей пользователей почты, переносят получателей из настроек старого формата и очищают кеш сортировки последних получателей.

Метод `onAfterDiskAjaxAction` устарел, и ядро его не вызывает. Страницы в справочнике у метода нет.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [convertRights](convert-rights.md) | Отбирает из кодов прав доступа коды получателей и приводит их к верхнему регистру | |
| [migrateData](migrate-data.md) | Переносит последних получателей из настроек пользователей старого формата | |
| [getMailUserId](get-mail-user-id.md) | Возвращает идентификаторы пользователей почты из кодов получателей | |
| [cleanSortCache](clean-sort-cache.md) | Удаляет кеш сортировки последних получателей пользователя | |

## Коды получателей {#codes}

Метод `merge` разбирает код получателя по образцам из метода [Bitrix\Main\UI\EntitySelector\Converter::getCompatEntities](../ui/entity-selector/converter/get-compat-entities.md). Регистр букв в коде не важен.

| Код | Тип элемента `ENTITY_ID` | Идентификатор `ITEM_ID` |
| --- | --- | --- |
| `U1` | `user` | `1` |
| `SG3` | `project` | `3` |
| `DR5` | `department` | `5` |
| `D5` | `department` | `5:F` |
| `MC7` | `mail-contact` | `7` |
| `CRMCONTACT10`, `CRMCOMPANY10`, `CRMLEAD10`, `CRMDEAL10`, `CRMQUOTE10`, `CRMORDER10`, `CRMPRODUCT10` | `crm-contact`, `crm-company`, `crm-lead`, `crm-deal`, `crm-quote`, `crm-order`, `crm-product` | `10` |
| `SNTR4` | `structure-node` | `4` |
| `SNT4` | `structure-node` | `4:F` |

Метод `merge` не записывает код, который не подходит ни под один образец, например `G2` или `UA`.

## Поля {#fields}

### Основные поля

Класс не объявляет своих полей и наследует карту полей от класса `EntityUsageTable`.

| Поле | Тип | Обязательное | Описание |
| --- | --- | --- | --- |
| `USER_ID` | `IntegerField` | да | Идентификатор пользователя, который выбрал элемент. Часть первичного ключа |
| `ITEM_ID` | `StringField` | да | Идентификатор выбранного элемента, например `5` или `5:F`. Часть первичного ключа |
| `ENTITY_ID` | `StringField` | да | Тип выбранного элемента, например `user`, `project` или `department`. Часть первичного ключа |
| `CONTEXT` | `StringField` | да | Контекст — место, где пользователь выбрал элемент. Метод `merge` записывает контекст в верхнем регистре. Часть первичного ключа |
| `ITEM_ID_INT` | `IntegerField` | да | Число из идентификатора элемента, по умолчанию — `0` |
| `PREFIX` | `StringField` | нет | Префикс кода получателя, например `U`, `SG` или `DR`. По умолчанию — пустая строка |
| `LAST_USE_DATE` | `DatetimeField` | да | Дата последнего выбора. По умолчанию — текущие дата и время |

Первичный ключ составной — из полей `USER_ID`, `ITEM_ID`, `ENTITY_ID` и `CONTEXT`.

### Вычисляемые поля

| Поле | Описание |
| --- | --- |
| `CODE` | Код получателя — префикс и идентификатор, например `U1`. У отделов поле убирает из кода суффикс `:F`, поэтому для идентификатора `5:F` код равен `D5` |
| `CODE_TYPE` | Группа кода — `U` для пользователя, `SG` для группы, `D` для отдела, `CRM` для элемента CRM. Для других типов — `NULL` |
| `CODE_USER_ID` | Идентификатор пользователя из `ITEM_ID_INT`, если выбранный элемент — пользователь. Для других типов — `NULL` |
| `MAX_LAST_USE_DATE` | Наибольшая дата выбора, функция `MAX` по полю `LAST_USE_DATE`. Поле нужно для выборок с группировкой |

Выборка по маске `*` не возвращает вычисляемые поля. Перечислите их в ключе `select`.

### Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `USER` | [Bitrix\Main\UserTable](../user-table/index.md) | Пользователь из `USER_ID`, который выбрал элемент, соединение `INNER JOIN` |
| `CODE_USER` | [Bitrix\Main\UserTable](../user-table/index.md) | Выбранный пользователь, если `ENTITY_ID` равен `user`. Связь соединяет `ITEM_ID_INT` с идентификатором пользователя |
| `CODE_USER_CURRENT` | [Bitrix\Main\UserTable](../user-table/index.md) | Выбранный пользователь, если `ENTITY_ID` равен `user` и запись принадлежит текущему пользователю. Без авторизованного пользователя связь ищет записи пользователя с идентификатором `0` |

**Пример.** Код записывает четыре кода получателей пользователя с идентификатором `1` в контексте `demo_api_context` и читает записи. Код `G2` не подходит ни под один образец, и метод `merge` его не записывает. Блок `finally` удаляет записи контекста:

```php
<?php
use Bitrix\Main\FinderDestTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = [
    '=USER_ID' => 1,
    '=CONTEXT' => 'DEMO_API_CONTEXT',
];

try
{
    FinderDestTable::merge([
        'USER_ID' => 1,
        'CODE' => ['U1', 'SG3', 'DR5', 'D5', 'G2'],
        'CONTEXT' => 'demo_api_context',
    ]);

    $rows = FinderDestTable::getList([
        'select' => ['ENTITY_ID', 'ITEM_ID', 'CODE'],
        'filter' => $filter,
        'order' => ['ENTITY_ID' => 'ASC', 'ITEM_ID' => 'ASC'],
    ]);

    $items = [];
    while ($row = $rows->fetch())
    {
        $items[] = $row['ENTITY_ID'] . ' ' . $row['ITEM_ID'] . ' ' . $row['CODE'];
    }

    echo implode('; ', $items);
}
finally
{
    FinderDestTable::deleteByFilter($filter);
}
```

Код выведет `department 5 DR5; department 5:F D5; project 3 SG3; user 1 U1`.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\UI\EntitySelector\EntityUsageTable](../ui/entity-selector/entity-usage-table/index.md). Класс `EntityUsageTable` наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md).

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| `merge` | Принимает код получателя в ключе `CODE` вместо пары ключей `ENTITY_ID` и `ITEM_ID`. В ключе `CODE` можно передать массив кодов, тогда метод записывает каждый код отдельно. Метод не записывает код, который не подходит ни под один образец. Если не передать `USER_ID`, метод берет текущего пользователя. Без пользователя, кода или строки контекста в `CONTEXT` метод ничего не записывает. После записи метод очищает кеш сортировки последних получателей пользователя методом [cleanSortCache](clean-sort-cache.md). Метод ничего не возвращает, а метод `EntityUsageTable::merge` возвращает `true` или `false` |

Метод `merge` добавляет запись или, если запись с таким ключом уже есть, обновляет в ней дату `LAST_USE_DATE`. Метод не отправляет события ORM и не проверяет поля.

### Унаследованные методы {#inherited-methods}

- Класс наследует от `EntityUsageTable` метод `getCompatEntities` и метод `deleteByFilter` трейта [DeleteByFilterTrait](../orm/data/internal/delete-by-filter-trait/index.md).
- Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [ui.entity-selector](../../../ui/entity-selector/index.md)
- [Провайдеры данных в ui.entity-selector](../../../ui/entity-selector/data-providers.md)
- [UserTable](../user-table/index.md)
