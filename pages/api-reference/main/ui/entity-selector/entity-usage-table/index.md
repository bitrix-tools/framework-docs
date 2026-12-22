---
title: EntityUsageTable — ORM-класс недавно выбранных элементов
description: Класс Bitrix\Main\UI\EntitySelector\EntityUsageTable записывает и читает через ORM элементы, которые пользователь недавно выбирал в диалоге ui.entity-selector, — тип элемента, идентификатор, контекст и дату выбора.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\EntitySelector`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `EntityUsageTable` — ORM-класс недавно выбранных элементов. В эту таблицу диалог выбора [ui.entity-selector](../../../../../ui/entity-selector/index.md) сохраняет элементы, которые выбрал пользователь, и из нее заполняет вкладку недавних элементов. Одна запись — один элемент, например пользователь или группа, которого пользователь выбрал в одном контексте. Контекст — строка, которая отделяет историю одного диалога от другого, например `MY_MODULE_RESPONSIBLE`.

Обычно диалог сам записывает и читает недавние элементы. Методы класса нужны, когда модуль ведет историю выбора сам, например сохраняет недавние элементы своего поиска, или очищает историю своего контекста.

- Записать элемент — метод [merge](merge.md). Он добавляет элемент или обновляет дату выбора, если элемент уже есть.
- Прочитать записи, например недавние элементы пользователя в одном контексте, — методы `getList`, `query` и другие методы выборки [DataManager](../../../orm/data/data-manager/index.md).
- Удалить записи по фильтру — метод `deleteByFilter` трейта [DeleteByFilterTrait](../../../orm/data/internal/delete-by-filter-trait/index.md).

С той же таблицей работает класс [FinderDestTable](../../../finder-dest-table/index.md). Он наследует `EntityUsageTable` и записывает элементы по кодам получателей вида `U1` или `DR5`.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [merge](merge.md) | Добавляет недавно выбранный элемент или обновляет дату его выбора | |
| [getCompatEntities](get-compat-entities.md) | Возвращает правила соответствия кодов получателей и типов элементов | |

## Поля {#fields}

### Основные поля

| Поле | Тип | Обязательное | Описание |
| --- | --- | --- | --- |
| `USER_ID` | `IntegerField` | да | Идентификатор пользователя, который выбрал элемент. Часть первичного ключа |
| `ITEM_ID` | `StringField` | да | Идентификатор выбранного элемента, например `5` или `5:F`. Часть первичного ключа |
| `ENTITY_ID` | `StringField` | да | Тип выбранного элемента, например `user`, `project` или `department`. Часть первичного ключа |
| `CONTEXT` | `StringField` | да | Контекст — место, где пользователь выбрал элемент. Метод [merge](merge.md) записывает контекст в верхнем регистре. Часть первичного ключа |
| `ITEM_ID_INT` | `IntegerField` | да | Число из идентификатора элемента, по умолчанию — `0` |
| `PREFIX` | `StringField` | нет | Префикс кода получателя, например `U`, `SG` или `DR`. По умолчанию — пустая строка |
| `LAST_USE_DATE` | `DatetimeField` | да | Дата последнего выбора. По умолчанию — текущие дата и время |

Первичный ключ составной — из полей `USER_ID`, `ITEM_ID`, `ENTITY_ID` и `CONTEXT`.

### Вычисляемые поля

Поля нужны для совместимости с классом [FinderDestTable](../../../finder-dest-table/index.md), который работает с кодами получателей.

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
| `USER` | [Bitrix\Main\UserTable](../../../user-table/index.md) | Пользователь из `USER_ID`, который выбрал элемент, соединение `INNER JOIN` |
| `CODE_USER` | [Bitrix\Main\UserTable](../../../user-table/index.md) | Выбранный пользователь, если `ENTITY_ID` равен `user`. Связь соединяет `ITEM_ID_INT` с идентификатором пользователя |
| `CODE_USER_CURRENT` | [Bitrix\Main\UserTable](../../../user-table/index.md) | Выбранный пользователь, если `ENTITY_ID` равен `user` и запись принадлежит текущему пользователю. Без авторизованного пользователя связь ищет записи пользователя с идентификатором `0` |

## Как ядро очищает таблицу {#cleanup}

Метод [merge](merge.md) не ограничивает число записей. Ядро очищает таблицу с помощью агента `Bitrix\Main\UI\EntitySelector\EntityUsageCleanupAgent::run`. Модуль `main` запускает агента раз в сутки в 04:35 по времени сервера. Если за один запуск агент не успел удалить все лишние записи, он повторяет запуск через минуту.

Очистка идет по двум правилам:

- Агент удаляет записи, которые не выбирали дольше срока из настройки `entity_usage_retention_days` модуля `main`. По умолчанию срок — `180` дней. Значение `0` отключает правило.
- Агент оставляет у каждого пользователя в каждом контексте не больше заданного числа записей одного типа элемента — самые новые по дате выбора. Агент удаляет остальные записи. Настройка `entity_usage_context_limit` модуля `main` задает это число, по умолчанию — `200`, не меньше `100`. Значение `0` отключает правило.

Диалог выбора проверяет второе правило еще и сам — сразу после того, как сохранил недавние элементы. Только агент удаляет записи, которые модуль сам пишет методом `merge`.

**Пример.** Код записывает три элемента для пользователя с идентификатором `1` в контексте `demo_api_context` и читает записи с кодами получателей. Блок `finally` удаляет записи контекста:

```php
<?php
use Bitrix\Main\UI\EntitySelector\EntityUsageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = [
    '=USER_ID' => 1,
    '=CONTEXT' => 'DEMO_API_CONTEXT',
];

try
{
    foreach ([['user', 1], ['department', '5:F'], ['my-entity', 'item7']] as [$entityId, $itemId])
    {
        EntityUsageTable::merge([
            'USER_ID' => 1,
            'CONTEXT' => 'demo_api_context',
            'ENTITY_ID' => $entityId,
            'ITEM_ID' => $itemId,
        ]);
    }

    $rows = EntityUsageTable::getList([
        'select' => ['ENTITY_ID', 'ITEM_ID', 'ITEM_ID_INT', 'CODE'],
        'filter' => $filter,
        'order' => ['ENTITY_ID' => 'ASC'],
    ]);

    while ($row = $rows->fetch())
    {
        echo implode(' ', $row) . PHP_EOL;
    }
}
finally
{
    EntityUsageTable::deleteByFilter($filter);
}
```

Код выведет:

```text
department 5:F 5 D5
my-entity item7 7 item7
user 1 1 U1
```

Тип `my-entity` не входит в правила класса [Converter](../converter/index.md), поэтому у записи нет префикса, и код равен идентификатору.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../../orm/data/data-manager/index.md) и использует трейт [DeleteByFilterTrait](../../../orm/data/internal/delete-by-filter-trait/index.md).

Класс [FinderDestTable](../../../finder-dest-table/index.md) наследует `EntityUsageTable` и переопределяет метод `merge`. Метод `merge` этого класса принимает коды получателей вместо пары `ENTITY_ID` и `ITEM_ID`.

### Унаследованные методы {#inherited-methods}

- Метод `deleteByFilter` удаляет записи по фильтру так же, как в трейте [DeleteByFilterTrait](../../../orm/data/internal/delete-by-filter-trait/index.md).
- Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают так же, как в классе [DataManager](../../../orm/data/data-manager/index.md).

## Смотрите также

- [FinderDestTable](../../../finder-dest-table/index.md)
- [Converter](../converter/index.md)
- [ui.entity-selector](../../../../../ui/entity-selector/index.md)
- [Провайдеры данных в ui.entity-selector](../../../../../ui/entity-selector/data-providers.md)
