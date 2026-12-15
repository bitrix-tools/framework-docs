---
title: UserAccessTable — ORM-класс кодов доступа пользователей
description: Класс Bitrix\Main\UserAccessTable читает через ORM коды доступа пользователей — строки вида U1, G1 или D1, которые выдают провайдеры кодов доступа.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UserAccessTable` — ORM-класс таблицы кодов доступа пользователей. Код доступа — строка, которая обозначает пользователя, его группу, отдел или другое объединение, например `U1` или `G1`. Модули выдают права на коды доступа и по таблице узнают, какие коды есть у пользователя. Например, так делает метод [UserModel::getAccessCodes](../access/user/user-model/get-access-codes.md).

Провайдер кодов доступа добавляет записи в таблицу. Провайдер `user` выдает пользователю код `U` с его идентификатором. Провайдер `group` выдает коды `G` с идентификаторами активных групп, в которых пользователь состоит с учетом дат членства, и код `G2` группы всех пользователей. Модули регистрируют свои провайдеры через событие `OnAuthProvidersBuildList`.

Методы `getList`, `query` и другие методы выборки [DataManager](../orm/data/data-manager/index.md) читают коды. Чтобы добавить или удалить код, используйте методы `CAccess::AddCode` и `CAccess::RemoveCode` классического API. Они очищают кеш кодов пользователя, а методы записи `UserAccessTable` его не очищают. Класс [AccessCode](../access/access-code/index.md) разбирает код на тип объекта и идентификатор.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [validateProviderId](validate-provider-id.md) | Возвращает валидаторы поля `PROVIDER_ID` | |
| [validateAccessCode](validate-access-code.md) | Возвращает валидаторы поля `ACCESS_CODE` | |

## Поля

| Поле | Тип | Описание |
| --- | --- | --- |
| `USER_ID` | `IntegerField` | Идентификатор пользователя. Часть первичного ключа |
| `PROVIDER_ID` | `StringField` | Идентификатор провайдера, который выдал код, например `user` или `group`. До 50 символов. Часть первичного ключа |
| `ACCESS_CODE` | `StringField` | Код доступа, например `U1` или `G1`. До 100 символов. Часть первичного ключа |

Первичный ключ составной — из всех трех полей. У класса нет связей с другими ORM-классами.

**Пример.** Код выводит коды доступа, которые провайдер `group` выдал пользователю с идентификатором `1`:

```php
<?php
use Bitrix\Main\UserAccessTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$codes =
    UserAccessTable::query()
        ->setSelect(['ACCESS_CODE'])
        ->where('USER_ID', 1)
        ->where('PROVIDER_ID', 'group')
        ->setOrder(['ACCESS_CODE' => 'ASC'])
        ->fetchAll()
;

echo implode(', ', array_column($codes, 'ACCESS_CODE'));
```

Код выведет `G1, G2, G3, G4`.

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../orm/data/data-manager/index.md).

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [isCacheable](../orm/data/data-manager/is-cacheable.md) | Возвращает `false`. ORM не кеширует выборки таблицы, параметр `cache` в `getList` не действует |

### Унаследованные методы

Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../orm/data/data-manager/index.md).

## Смотрите также

- [AccessCode](../access/access-code/index.md)
- [UserModel::getAccessCodes](../access/user/user-model/get-access-codes.md)
- [UserGroupTable](../user-group-table/index.md)
