---
title: UserDataProvider — провайдер полей списка сотрудников
description: Класс Bitrix\Main\Filter\UserDataProvider строит поля фильтра main.ui.filter для списка сотрудников и скрывает поля по правам и настройкам портала.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UserDataProvider` описывает поля фильтра списка сотрудников: имя, отдел, права, даты, контакты. Список полей задан в самом классе, а настройки `Bitrix\Main\Filter\UserSettings` ограничивают его белым списком.

Провайдер передают в [Filter::__construct](../filter/construct.md), когда фильтр строится по таблице пользователей.

Фрагмент:

```php
$filter = new \Bitrix\Main\Filter\Filter(
    'user_filter',
    new \Bitrix\Main\Filter\UserDataProvider(new \Bitrix\Main\Filter\UserSettings(['ID' => 'user_filter']))
);
```

## Наследование

Класс наследует `Bitrix\Main\Filter\EntityDataProvider`, а не базовый [DataProvider](../data-provider/index.md) напрямую. Поэтому работу с пользовательскими полями он получает от `EntityDataProvider`, а список полей задает сам.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Принимает настройки списка сотрудников | |
| [extranetSite](extranet-site.md) | Проверяет, открыт ли список на экстранет-сайте | |
| [getFiredAvailability](get-fired-availability.md) | Проверяет, показывать ли поле уволенных | |
| [getExtranetAvailability](get-extranet-availability.md) | Проверяет, показывать ли поле экстранет-пользователей | |
| [getInvitedAvailability](get-invited-availability.md) | Проверяет, показывать ли поле приглашенных | |
| [getIntegratorAvailability](get-integrator-availability.md) | Проверяет, показывать ли поле интеграторов | |
| [getAdminAvailability](get-admin-availability.md) | Проверяет, показывать ли поле администраторов | |
| [getVisitorAvailability](get-visitor-availability.md) | Проверяет, показывать ли поле посетителей | |

### Чем отличается эта реализация

| Метод | Чем отличается эта реализация |
| --- | --- |
| [getSettings](../data-provider/get-settings.md) | Возвращает `UserSettings`, которые передали в конструктор |
| [prepareFields](../data-provider/prepare-fields.md) | Список полей фиксирован, а видимость части полей решают статические методы |
| [prepareFieldData](../data-provider/prepare-field-data.md) | Варианты зависят от поля: пол, страны, отдел, интегратор |

Защищенный метод `getFieldName` возвращает название поля: оно берется из языковых фраз `MAIN_USER_FILTER_*`.

## Как Filter вызывает методы провайдера

| Метод провайдера | Кто вызывает | Зачем |
| --- | --- | --- |
| `getSettings` | `Filter::getValue` | Берет идентификатор настроек, чтобы прочитать сохраненные значения `main.ui.filter` |
| `prepareFields` | `Filter::getFields` | Строит поля списка сотрудников |
| `prepareFieldData` | `Field::prepareData`, его вызывает `Field::assemble` | Дозаполняет поля, помеченные как `partial` |

## Особенности

- Список полей фиксирован и задан в методе `prepareFields`. Поле попадает в фильтр, если прошло проверку белого списка и проверку условия показа.
- Белый список задают настройки: если список пуст, проходят все поля. Поле без своего белого списка проходит всегда, даже когда белый список задан: так в фильтр попадают `ID`, `FIRED`, `IS_ONLINE`.
- Условие показа задано для полей `EXTRANET`, `INVITED`, `VISITOR`, `INTEGRATOR` и `ADMIN`. Для остальных полей условие не задано, поэтому они проходят проверку белого списка.
- Названия полей берутся из языковых фраз `MAIN_USER_FILTER_<код поля>`. Для поля `INTEGRATOR` название определяется отдельно: если портал переименовал интеграторов, берется другая фраза.
- Результаты проверок кешируются в статических переменных на время хита: права пользователя и настройки портала повторно не читаются.

## Примеры

**Пример.** Настройки ограничивают список полей белым списком, а фильтр выводит те поля, что прошли проверку. Поля без своего белого списка и поля с выполненным условием показа остаются:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Filter\UserDataProvider;
use Bitrix\Main\Filter\UserSettings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = new UserSettings([
    'ID' => 'user_filter',
    'WHITE_LIST' => ['FULL_NAME', 'NAME', 'LOGIN', 'EMAIL'],
]);
$filter = new Filter('user_filter', new UserDataProvider($settings));

echo implode(', ', array_keys($filter->getFields()));
```

Код выведет:

```text
ID, NAME, LAST_NAME, FIRED, ADMIN, IS_ONLINE, LOGIN, EMAIL
```

## Смотрите также

- [EntitySettings](../entity-settings/index.md)
- [DataProvider](../data-provider/index.md)
- [Filter::__construct](../filter/construct.md)
