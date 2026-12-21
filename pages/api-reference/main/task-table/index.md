---
title: TaskTable — ORM-класс уровней доступа
description: Класс Bitrix\Main\TaskTable читает через ORM уровни доступа — именованные наборы операций с буквой, которые модули назначают группам пользователей.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `TaskTable` — ORM-класс уровней доступа. Уровень доступа — именованный набор операций модуля с буквой, например, уровень Чтение с буквой `R`. Модули объявляют уровни и проверяют по ним права групп, как описано в статье [Права на модули](../../../security/access-control.md#module-permissions).

Методы выборки [DataManager](../orm/data/data-manager/index.md) читают уровни, когда нужно показать их список или узнать букву уровня. Уровни, операции в них и привязку уровня к группе хранят связанные ORM-классы.

Чтобы создать или изменить уровень, используйте методы `CTask::Add`, `CTask::Update`, `CTask::Delete` и `CTask::SetOperations` классического API. Они проверяют данные и поддерживают согласованность операций уровня.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [validateName](validate-name.md) | Возвращает валидаторы поля `NAME` | |
| [validateLetter](validate-letter.md) | Возвращает валидаторы поля `LETTER` | |
| [validateModuleId](validate-module-id.md) | Возвращает валидаторы поля `MODULE_ID` | |
| [validateSys](validate-sys.md) | Возвращает валидаторы поля `SYS` | |
| [validateDescription](validate-description.md) | Возвращает валидаторы поля `DESCRIPTION` | |
| [validateBinding](validate-binding.md) | Возвращает валидаторы поля `BINDING` | |

## Поля

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор уровня. Первичный ключ, заполняется автоматически |
| `NAME` | `StringField` | Название уровня, обязательное. До 100 символов |
| `LETTER` | `StringField` | Буква уровня, до одного символа. Ее возвращают методы, которые проверяют право по букве |
| `MODULE_ID` | `StringField` | Идентификатор модуля, которому принадлежит уровень, обязательное поле. До 50 символов |
| `SYS` | `StringField` | Признак системного уровня, обязательное поле. Значение `Y` — уровень создал модуль, значение `N` — уровень создал пользователь. Один символ |
| `DESCRIPTION` | `StringField` | Описание уровня. До 255 символов |
| `BINDING` | `StringField` | Привязка уровня. Значение `module` — право на модуль, значение `file` — право на файл или папку. До 50 символов |

Поле `NAME` у системного уровня — код уровня, например `main_denied`. Подпись для такого кода модуль хранит в языковом файле. Метод `CTask::GetLangTitle` ищет код в массиве из файла `modules/<модуль>/admin/task_description.php` и возвращает подпись. Если кода в массиве нет, метод возвращает сам код. Метод `CTask::GetList` добавляет подпись в результат в поле `TITLE`.

Системный уровень модуль создает методом `CTask::AddFromArray`, он записывает значение `Y` в поле `SYS`. Метод `CTask::Delete` удаляет только уровни со значением `N` в этом поле, системный уровень остается.

Значения поля `BINDING` модуль объявляет в методе `GetModuleTasks` класса установки. Уровни прав на файлы и папки главного модуля, например `fm_folder_access_denied`, используют привязку `file`, уровни прав на модуль — привязку `module`.

**Пример.** Код выводит буквы и коды уровней модуля `main` по возрастанию буквы:

```php
<?php
use Bitrix\Main\TaskTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$levels =
    TaskTable::query()
        ->setSelect(['NAME', 'LETTER'])
        ->where('MODULE_ID', 'main')
        ->setOrder(['LETTER' => 'ASC', 'NAME' => 'ASC'])
        ->fetchAll()
;

foreach ($levels as $level)
{
    echo $level['LETTER'] . ' ' . $level['NAME'] . PHP_EOL;
}
```

Например:

```text
D fm_folder_access_denied
D main_denied
P main_change_profile
Q Администраторы интернет-магазина
R fm_folder_access_read
R main_view_all_settings
T main_view_all_settings_change_profile
U fm_folder_access_workflow
V main_edit_subordinate_users
W fm_folder_access_write
W main_full_access
X fm_folder_access_full
```

## Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `ID` | [Bitrix\Main\TaskOperationTable](../task-operation-table/index.md) | Операции уровня. Связанный класс хранит пары «уровень — операция» и соединяется с `TaskTable` по полю `TASK_ID` |
| `ID` | `Bitrix\Main\GroupTaskTable` | Привязки уровней к группам. Связанный класс хранит пары «группа — уровень» и соединяется с `TaskTable` по полю `TASK_ID` |

Обратных связей в карте полей `TaskTable` нет. Ссылку объявляют связанные классы, у них есть поле `TASK` с типом `Bitrix\Main\TaskTable`.

## Методы трейтов

Класс подключает трейт [DeleteByFilterTrait](../orm/data/internal/delete-by-filter-trait/index.md), он добавляет метод записи:

| Метод | Трейт | Описание |
| --- | --- | --- |
| [deleteByFilter](../orm/data/internal/delete-by-filter-trait/delete-by-filter.md) | [DeleteByFilterTrait](../orm/data/internal/delete-by-filter-trait/index.md) | Удаляет уровни, которые подходят под фильтр, одним запросом |

Метод обходит проверки `CTask::Delete` и удаляет системные уровни вместе с пользовательскими. Операции уровня он не удаляет, записи в связанном классе остаются.

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md). Кроме описания таблицы в `getTableName` и `getMap`, класс не объявляет собственной логики выборки и записи.

### Унаследованные методы

Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [Права на модули](../../../security/access-control.md#module-permissions)
- [Уровни доступа](../../../security/access-control.md#access-levels)
- [TaskOperationTable](../task-operation-table/index.md)
