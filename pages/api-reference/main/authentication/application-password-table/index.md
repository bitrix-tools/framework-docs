---
title: ApplicationPasswordTable — ORM-класс паролей приложений
description: Класс Bitrix\Main\Authentication\ApplicationPasswordTable хранит пароли приложений пользователей, генерирует новые пароли и находит пароль приложения по введенному значению.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Authentication`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ApplicationPasswordTable` — ORM-класс паролей приложений. Пароль приложения дает внешней программе вход под пользователем без его основного пароля. Одна запись — один пароль одного пользователя для одного приложения из списка [ApplicationManager::getApplications](../application-manager/get-applications.md).

Класс нужен в трех задачах:

- создать пароль — сгенерировать значение методом [generatePassword](generate-password.md) и добавить запись методом `add`,
- проверить введенное значение — отличить пароль приложения от обычного пароля методом [isPassword](is-password.md) и найти запись методом [findPassword](find-password.md),
- показать или удалить пароли пользователя — методы `getList` и `delete` класса [DataManager](../../orm/data/data-manager/index.md).

Метод `add` хеширует значение поля `PASSWORD` перед записью. Метод `update` значение не хеширует. Чтобы сменить пароль, удалите запись и добавьте новую.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [generatePassword](generate-password.md) | Возвращает новый случайный пароль приложения | |
| [isPassword](is-password.md) | Проверяет, что строка по виду похожа на пароль приложения | |
| [findPassword](find-password.md) | Находит пароль приложения пользователя по введенному значению | |

## Поля {#fields}

Поля, отмеченные `*`, обязательны при добавлении записи.

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор пароля. Первичный ключ, ORM заполняет поле при добавлении |
| `USER_ID`\* | `IntegerField` | Идентификатор пользователя. Пользователь с таким идентификатором должен существовать, иначе `add` вернет ошибку |
| `APPLICATION_ID`\* | `StringField` | Идентификатор приложения — ключ `ID` из [ApplicationManager::getApplications](../application-manager/get-applications.md) |
| `PASSWORD`\* | `StringField` | Пароль. Метод `add` сохраняет хеш значения, а не само значение |
| `DIGEST_PASSWORD` | `StringField` | Хеш для HTTP Digest-авторизации. Метод `add` заполняет поле сам, если пользователь из `USER_ID` найден |
| `DATE_CREATE` | `DatetimeField` | Дата создания пароля. Метод `add` поле не заполняет, передайте значение сами |
| `DATE_LOGIN` | `DatetimeField` | Дата последнего входа по паролю. Метод `CUser::Authorize` обновляет поле при входе по этому паролю |
| `LAST_IP` | `StringField` | IP-адрес последнего входа по паролю. Метод `CUser::Authorize` обновляет поле при входе по этому паролю |
| `COMMENT` | `StringField` | Комментарий пользователя к паролю |
| `SYSCOMMENT` | `StringField` | Название программы, для которой создан пароль. Компонент `bitrix:main.app.passwords` сохраняет сюда вариант из ключа `OPTIONS` приложения |
| `CODE` | `StringField` | Код, который приложение сохраняет вместе с паролем. Ядро поле не читает |

### Связи

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `USER` | [Bitrix\Main\UserTable](../../user-table/index.md) | Пользователь с идентификатором из `USER_ID`, соединение `INNER JOIN` |

## Создать пароль {#add}

Значение пароля метод [generatePassword](generate-password.md) создает, а метод `add` сохраняет его хеш. Покажите пароль пользователю сразу после создания. Из базы его уже не получить.

**Пример.** Код создает пароль приложения `demo_reports` для пользователя с идентификатором `1` и выводит пароль:

```php
<?php
use Bitrix\Main\Authentication\ApplicationPasswordTable;
use Bitrix\Main\Type\DateTime;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$password = ApplicationPasswordTable::generatePassword();

$result = ApplicationPasswordTable::add([
    'USER_ID' => 1,
    'APPLICATION_ID' => 'demo_reports',
    'PASSWORD' => $password,
    'DATE_CREATE' => new DateTime(),
    'COMMENT' => 'Report export',
]);

if ($result->isSuccess())
{
    echo 'Password ' . $result->getId() . ': ' . $password;
}
else
{
    echo implode('; ', $result->getErrorMessages());
}
```

## Удалить пароль {#delete}

Метод `delete` удаляет запись. На следующем хите пользователь выходит во всех сессиях, открытых по паролям приложения из `APPLICATION_ID`.

Метод `deleteByFilter` удаляет записи по фильтру одним запросом. Сессии, открытые по удаленным паролям, продолжают работать. Пустой фильтр метод не принимает и выбрасывает `Bitrix\Main\ArgumentException`.

**Пример.** Код удаляет пароль с идентификатором `15`, если пароль принадлежит текущему пользователю:

```php
<?php
use Bitrix\Main\Authentication\ApplicationPasswordTable;
use Bitrix\Main\Engine\CurrentUser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$id = 15;

$row = ApplicationPasswordTable::getRow([
    'select' => ['ID'],
    'filter' => [
        '=ID' => $id,
        '=USER_ID' => CurrentUser::get()->getId(),
    ],
]);

if ($row !== null)
{
    ApplicationPasswordTable::delete($id);
}
```

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../orm/data/data-manager/index.md).

### Унаследованные методы {#inherited-methods}

Методы выборки `getList`, `getByPrimary`, `getRow`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../../orm/data/data-manager/index.md). Отличия методов `add`, `update` и `delete` описаны выше.

## Смотрите также

- [Application](../application/index.md)
- [ApplicationManager](../application-manager/index.md)
- [Context::getApplicationPasswordId](../context/get-application-password-id.md)
