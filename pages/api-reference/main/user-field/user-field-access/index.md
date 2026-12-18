---
title: UserFieldAccess — проверка прав на пользовательские поля
description: Абстрактный класс Bitrix\Main\UserField\UserFieldAccess проверяет, с какими пользовательскими полями работает пользователь, и готовит фильтр по доступным объектам.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UserField`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс проверяет, с какими пользовательскими полями работает пользователь, и закрывает четыре действия: чтение, создание, изменение и удаление. Отдельно он готовит фильтр по кодам объектов, к полям которых у пользователя есть доступ.

Класс используют контроллер `Bitrix\Main\Controller\UserFieldConfig` и компонент настройки полей `Bitrix\Main\UserField\ConfigComponent`. Через них настраивают пользовательские поля в интерфейсе. Как устроены поля и их типы, читайте в статье [Пользовательские поля](../../../../cms-basics/userfields.md).

Права на записи объектов класс не проверяет. Он отвечает на вопрос, с полями каких объектов работает пользователь, а сами объекты перечисляет наследник.

Класс абстрактный. Модуль объявляет свой класс-наследник в файле `.settings.php`, а наследник возвращает коды `ENTITY_ID` доступных объектов. Готовый объект создает [getInstance](get-instance.md) по коду модуля.

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `SETTINGS_USER_FIELD_KEY` | `userField` | Ключ верхнего уровня в файле `.settings.php` модуля |
| `SETTINGS_ACCESS_CLASS_KEY` | `access` | Ключ внутри `userField`, в котором записано имя класса-наследника |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| `__construct` | Создает объект и запоминает пользователя | |
| [getInstance](get-instance.md) | Создает объект доступа по настройкам модуля | |
| [setUserId](set-user-id.md) | Заменяет пользователя, для которого проверяют права | |
| [getUserId](get-user-id.md) | Возвращает идентификатор пользователя | |
| [getRestrictedTypes](get-restricted-types.md) | Возвращает коды запрещенных типов полей | |
| [getRestrictedTypesForEntity](get-restricted-types-for-entity.md) | Возвращает запрещенные типы для конкретного объекта | |
| [getDefaultSettings](get-default-settings.md) | Возвращает настройки нового поля по умолчанию | |
| [canReadWithFilter](can-read-with-filter.md) | Проверяет, что фильтр можно применить к списку полей | |
| [prepareFilter](prepare-filter.md) | Заменяет в фильтре коды объектов на доступные пользователю | |
| [canRead](can-read.md) | Проверяет чтение поля | |
| [canAdd](can-add.md) | Проверяет создание поля | |
| [canUpdate](can-update.md) | Проверяет изменение поля | |
| [canDelete](can-delete.md) | Проверяет удаление поля | |

## Как создать наследника

Наследник реализует защищенный метод `getAvailableEntityIds`. Метод возвращает коды `ENTITY_ID` объектов, с полями которых работает пользователь. Базовый класс вызывает его при каждой проверке прав и при подготовке фильтра.

Модуль записывает имя наследника в файл `.settings.php`. Фрагмент из файла модуля `crm`:

```php
'userField' => [
    'value' => [
        'access' => '\\Bitrix\\Crm\\UserField\\Access',
    ],
],
```

**Пример.** Минимальный наследник с фиксированным списком объектов:

```php
<?php
use Bitrix\Main\UserField\UserFieldAccess;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DealFieldAccess extends UserFieldAccess
{
    protected function getAvailableEntityIds(): array
    {
        return ['CRM_DEAL', 'CRM_COMPANY'];
    }
}

$access = new DealFieldAccess(1);

var_export($access->canReadWithFilter(['ENTITY_ID' => 'CRM_DEAL']));
```

Код выведет `true`.

## Реализации

- `crm` — класс `\Bitrix\Crm\UserField\Access` возвращает объекты типов CRM, к полям которых у пользователя есть право управлять полями или удалять их.
- `catalog` — класс `\Bitrix\Catalog\UserField\UserFieldAccess` возвращает разделы инфоблоков каталога, складские документы и склады, к которым у пользователя есть доступ.
- `imopenlines` — класс `\Bitrix\ImOpenLines\UserField\Access` возвращает объект сессий открытых линий, если пользователь может менять настройки.
- `rpa` — класс `\Bitrix\Rpa\UserField\UserFieldAccess` возвращает процессы, которые пользователь может редактировать.
- `sign` — класс `\Bitrix\Sign\UserFields\UserFieldAccess` возвращает объекты динамических полей участников и реквизитов.

## Смотрите также

- [UserFieldTable](../../user-field-table/index.md)
- [Пользовательские поля](../../../../cms-basics/userfields.md)
