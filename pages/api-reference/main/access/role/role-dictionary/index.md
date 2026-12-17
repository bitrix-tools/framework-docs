---
title: RoleDictionary — словарь ролей подсистемы прав
description: Абстрактный класс Bitrix\Main\Access\Role\RoleDictionary — основа словаря ролей модуля. Наследник объявляет коды системных ролей, а метод getRoleName переводит код в название на языке интерфейса.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Role`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `RoleDictionary` — основа словаря ролей подсистемы прав модуля. Наследник объявляет константы с кодами системных ролей, например `CATALOG_ROLE_DIRECTOR`. Обычно коды совпадают с кодами фраз в языковом файле наследника. Модуль записывает код в поле `NAME` системной роли в [ORM-классе ролей](../access-role-table/index.md), а метод [getRoleName](get-role-name.md) возвращает название роли на языке интерфейса.

Наследник [RoleUtil](../role-util/index.md) задает класс словаря методом `getRoleDictionaryClass`, как описано в разделе [Как написать наследника](../role-util/index.md#extend). Словарь использует метод [updateTitle](../role-util/update-title.md).

Класс реализует интерфейс [AccessibleRoleDictionary](../accessible-role-dictionary/index.md). Интерфейс объявляет один метод — `getRoleName`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getRoleName](get-role-name.md) | Возвращает название роли на языке интерфейса по коду. Статический метод | |

## Как написать наследника {#extend}

Наследник объявляет константы с кодами ролей. Абстрактных методов у класса нет. Метод [getRoleName](get-role-name.md) подключает языковой файл, который соответствует файлу класса-наследника. Поэтому языковой файл наследника обычно лежит в каталоге `lang/<язык>/` модуля по тому же относительному пути, что и файл класса, и содержит фразы с кодами из констант. Например, словарю `catalog/lib/Access/Role/RoleDictionary.php` соответствует файл `catalog/lang/ru/lib/Access/Role/RoleDictionary.php`.

## Наследники

Наследники объявляют константы с кодами ролей. Классы модулей `bizproc` и `biconnector` объявлены как `final`.

| Класс | Модуль | Отличия от базового класса |
| --- | --- | --- |
| `Bitrix\Tasks\Access\Role\RoleDictionary` | `tasks` | Добавляет статический метод `getAvailableRoles`. Кроме системных ролей объявляет константы ролей участников задачи со значениями `O`, `R`, `A`, `U`. Языковых фраз для них нет, поэтому `getRoleName` возвращает их без изменений |
| `Bitrix\Catalog\Access\Role\RoleDictionary` | `catalog` | — |
| `Bitrix\HumanResources\Access\Role\RoleDictionary` | `humanresources` | Переопределяет метод [getRoleName](get-role-name.md) и для кода `HUMAN_RESOURCES_ROLE_ADMIN` возвращает текст фразы `HUMAN_RESOURCES_ROLE_STRUCTURE_ADMIN`. Добавляет статический метод `getConstants`, который возвращает массив `код роли => имя константы` |
| `Bitrix\Mail\Access\Role\RoleDictionary` | `mail` | — |
| `Bitrix\Bizproc\Internal\Access\Role\RoleDictionary` | `bizproc` | — |
| `Bitrix\BIConnector\Access\Role\RoleDictionary` | `biconnector` | — |

Класс `Bitrix\Note\Internal\Access\Role\RoleDictionary` модуля `note` не наследует `RoleDictionary` и не реализует интерфейс [AccessibleRoleDictionary](../accessible-role-dictionary/index.md). Наследник `RoleUtil` модуля `note` все равно возвращает его из метода `getRoleDictionaryClass`, потому что метод `updateTitle` вызывает у словаря только `getRoleName`. Версия `getRoleName` модуля `note` возвращает `null`, если для кода нет фразы.

Наследник `RoleUtil` модуля `sender` использует как словарь сам базовый класс `RoleDictionary`. Модуль `sender` сохраняет системные роли с уже переведенными названиями, поэтому `getRoleName` возвращает их без изменений.

## Пример

**Пример.** Код выводит названия системных ролей модуля `catalog`:

```php
<?php
use Bitrix\Catalog\Access\Role\RoleDictionary;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

if (Loader::includeModule('catalog'))
{
    $codes = [
        RoleDictionary::ROLE_DIRECTOR,
        RoleDictionary::ROLE_SALESMAN,
        RoleDictionary::ROLE_STOCKMAN,
    ];

    foreach ($codes as $code)
    {
        echo $code . ': ' . RoleDictionary::getRoleName($code) . "\n";
    }
}
```

На установке с русским языком интерфейса код выведет:

```text
CATALOG_ROLE_DIRECTOR: Руководитель
CATALOG_ROLE_SALESMAN: Менеджер
CATALOG_ROLE_STOCKMAN: Кладовщик
```

## Смотрите также

- [RoleUtil](../role-util/index.md)
- [RoleUtil::updateTitle](../role-util/update-title.md)
- [AccessRoleTable](../access-role-table/index.md)
