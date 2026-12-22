---
title: UserCounterTable — ORM-класс счетчиков пользователей
description: Класс Bitrix\Main\UserCounterTable читает через ORM счетчики пользователей — числа по коду и сайту, которые модули показывают пользователю, например число новых записей.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UserCounterTable` — ORM-класс счетчиков пользователей. Одна запись — значение одного счетчика пользователя на одном сайте или на всех сайтах сразу. Модули хранят здесь числа, которые показывают пользователю, например число новых записей или задач.

Методы `getList`, `query` и другие методы выборки [DataManager](../orm/data/data-manager/index.md) читают счетчики, например по коду или по тегу. Чтобы изменить счетчик, используйте класс `CUserCounter` классического API:

- `CUserCounter::Set` задает значение счетчика,
- `CUserCounter::Increment` и `CUserCounter::Decrement` увеличивают и уменьшают значение,
- `CUserCounter::Clear` сбрасывает значение в `0` и записывает дату сброса,
- `CUserCounter::GetValue` и `CUserCounter::GetValues` читают значения с учетом счетчиков для всех сайтов.

Методы `CUserCounter` очищают кеш счетчиков пользователя и отправляют новое значение в браузер через модуль `pull`, если он работает. Методы записи `UserCounterTable` этого не делают.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [validateSiteId](validate-site-id.md) | Возвращает валидаторы поля `SITE_ID` | |
| [validateCode](validate-code.md) | Возвращает валидаторы поля `CODE` | |
| [validateSent](validate-sent.md) | Возвращает валидаторы поля `SENT` | |
| [validateTag](validate-tag.md) | Возвращает валидаторы поля `TAG` | |

## Поля {#fields}

### Основные поля

| Поле | Тип | Обязательное | Описание |
| --- | --- | --- | --- |
| `USER_ID` | `IntegerField` | нет | Идентификатор пользователя, которому принадлежит счетчик. Часть первичного ключа |
| `SITE_ID` | `StringField` | нет | Идентификатор сайта счетчика. Значение `**` — счетчик для всех сайтов, константа `CUserCounter::ALL_SITES`. До двух символов. Часть первичного ключа |
| `CODE` | `StringField` | нет | Код счетчика. До 50 символов. Часть первичного ключа |
| `TAG` | `StringField` | нет | Тег счетчика. Метод `CUserCounter::ClearByTag` сбрасывает счетчики по тегу. До 255 символов |
| `PARAMS` | `TextField` | нет | Дополнительные данные счетчика. Методы `CUserCounter` не заполняют поле |
| `SENT` | `StringField` | нет | Признак отправки нового значения через модуль `pull`. `0` — значение еще не отправили, `1` — отправили. Один символ |
| `CNT` | `IntegerField` | нет | Значение счетчика |
| `LAST_DATE` | `DatetimeField` | нет | Дата последнего сброса счетчика методом `CUserCounter::Clear` |
| `TIMESTAMP_X` | `DatetimeField` | нет | Дата, по которой метод `CUserCounter::DeleteOld` удаляет старые счетчики. Метод удаляет записи старше числа дней из настройки `user_counter_days` главного модуля, по умолчанию — 20 дней |

Первичный ключ составной — из полей `USER_ID`, `SITE_ID` и `CODE`. ORM не отмечает поля класса обязательными и не проверяет их заполнение.

### Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `USER` | [Bitrix\Main\UserTable](../user-table/index.md) | Пользователь с идентификатором из `USER_ID`, соединение `LEFT JOIN` |

Класс `UserTable` объявляет связь `COUNTER` с этим классом. Связь выбирает только счетчик с кодом `tasks_effective`.

**Пример.** Код задает счетчик `demo_api_counter` пользователя с идентификатором `1` для всех сайтов и читает его через ORM. Блок `finally` удаляет счетчик методом `CUserCounter::DeleteByCode`:

```php
<?php
use Bitrix\Main\UserCounterTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

try
{
    CUserCounter::Set(1, 'demo_api_counter', 5, CUserCounter::ALL_SITES, '', false);

    $counter = UserCounterTable::getRow([
        'select' => ['SITE_ID', 'CNT'],
        'filter' => [
            '=USER_ID' => 1,
            '=CODE' => 'demo_api_counter',
        ],
    ]);

    echo $counter['SITE_ID'] . ' ' . $counter['CNT'];
}
finally
{
    CUserCounter::DeleteByCode('demo_api_counter');
}
```

Код выведет `** 5`.

Последний аргумент `false` в вызове `CUserCounter::Set` отключает отправку значения через модуль `pull`.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md).

### Унаследованные методы {#inherited-methods}

Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [UserTable](../user-table/index.md)
- [DataManager::getList](../orm/data/data-manager/get-list.md)
