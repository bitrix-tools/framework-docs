---
title: UserFieldPermissionTable — ORM-класс прав на пользовательские поля
description: ORM-класс Bitrix\Main\UserField\Access\Permission\UserFieldPermissionTable хранит права на пользовательские поля. Наследует AccessPermissionTable и заменяет права ролей правами полей для кодов доступа.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UserField\Access\Permission`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UserFieldPermissionTable` хранит, каким кодам доступа разрешено видеть пользовательское поле в определенном типе объекта. Каждая запись связывает поле, тип объекта, код доступа и право.

Настройки видимости полей CRM читает и сохраняет менеджер `Bitrix\Crm\UserField\Visibility\VisibilityManager`. Он вызывает [getUserFieldsAccessCodes](get-user-fields-access-codes.md), чтобы получить разрешенные коды доступа, и [saveEntityConfiguration](save-entity-configuration.md), чтобы заменить их.

Обращайтесь к классу, когда нужно прочитать или заменить права на пользовательские поля напрямую. Права ролей подсистемы прав хранит родительский класс [AccessPermissionTable](../../../../access/permission/access-permission-table/index.md), он устроен иначе.

## Поля

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор записи, первичный ключ с автоинкрементом |
| `ENTITY_TYPE_ID` | `IntegerField` | Идентификатор типа объекта, к которому относится поле. Обязательное поле |
| `USER_FIELD_ID` | `IntegerField` | Идентификатор пользовательского поля. Обязательное поле |
| `ACCESS_CODE` | `StringField` | Код доступа, например `U1` для пользователя или `G2` для группы. Обязательное поле |
| `PERMISSION_ID` | `StringField` | Идентификатор права, например `1`. Обязательное поле |
| `VALUE` | `IntegerField` | Значение права. `1` — разрешено. Обязательное поле |
| `USER_FIELD` | `Reference` | Связь с пользовательским полем по `USER_FIELD_ID` |
| `USER_ACCESS` | `Reference` | Связь с кодами доступа пользователей по `ACCESS_CODE` |

Поля `ROLE_ID` из карты родительского класса здесь нет. Вместо роли запись ссылается на поле и тип объекта. Как это влияет на выборку прав в `UserModel::getPermission`, описано на странице [UserAccessibleInterface](../../user-accessible-interface/index.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [validateRow](validate-row.md) | Проверяет, нет ли запрета у родительского права для того же поля и кода доступа | |
| [getUserFieldsAccessCodes](get-user-fields-access-codes.md) | Возвращает разрешенные коды доступа по полям типа объекта | |
| [saveEntityConfiguration](save-entity-configuration.md) | Заменяет права поля на переданные коды доступа | |

## Переопределенные методы

| Метод | Чем отличается эта реализация |
| --- | --- |
| `cleanCache` | Вызывает `parent::cleanCache()`, затем сбрасывает кеш модели `UserFieldModel` |

## Наследование

Класс наследует [AccessPermissionTable](../../../../access/permission/access-permission-table/index.md). Родитель — абстрактный ORM-класс прав ролей, поэтому выборка и запись работают как в ORM-классе [DataManager](../../../../orm/data/data-manager/index.md).

### Унаследованные методы

- Методы выборки `getList`, `getRow`, `getById` и `query` и методы записи [add](../../../../orm/data/data-manager/add.md), [update](../../../../orm/data/data-manager/update.md) и `delete` работают как в классе [DataManager](../../../../orm/data/data-manager/index.md). Методы `add` и `update` вызывают проверку полей и обработчики, которые запрещают дочерние права.
- Метод [checkFields](../../../../access/permission/access-permission-table/check-fields.md) родителя проверяет поля записи и вызывает [validateRow](validate-row.md).
- Метод `deleteList` удаляет записи по фильтру ORM одним запросом `DELETE` и не отправляет события ORM.

## Смотрите также

- [AccessPermissionTable](../../../../access/permission/access-permission-table/index.md)
- [UserAccessibleInterface](../../user-accessible-interface/index.md)
- [DataManager](../../../../orm/data/data-manager/index.md)
