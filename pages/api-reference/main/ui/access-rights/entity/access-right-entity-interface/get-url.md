---
title: Получить адрес страницы участника AccessRightEntityInterface::getUrl
description: Метод AccessRightEntityInterface::getUrl возвращает адрес страницы участника интерфейса настройки прав — профиля пользователя, группы соцсети или отдела. Если страницы нет, метод возвращает пустую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessRightEntityInterface::getUrl` возвращает адрес страницы участника, например профиля пользователя. Интерфейс настройки прав может вывести название участника ссылкой на эту страницу.

Сигнатура метода в интерфейсе `Bitrix\Main\UI\AccessRights\Entity\AccessRightEntityInterface`:

```php
public function getUrl(): string;
```

## Возвращаемое значение

Метод возвращает адрес без домена, например `/company/personal/user/5/`. Если у участника нет страницы, метод возвращает пустую строку.

| Класс | Адрес |
| --- | --- |
| `User` | Каталог профилей из настройки `user_page` модуля `socialnetwork` для текущего сайта, затем `user/<идентификатор>/`. Без настройки — `SITE_DIR` и `company/personal/user/<идентификатор>/`. Для пользователя экстранета метод берет каталог из той же настройки для сайта экстранета, а без нее — `/extranet/contacts/personal/` |
| `SocnetGroup` | Адрес из шаблона `group_path_template` модуля `socialnetwork` для текущего сайта, по умолчанию — `/workgroups/group/#group_id#/`. Метод подставляет идентификатор вместо `#group_id#` или `#GROUP_ID#` |
| `Department` | Всегда `/company/structure.php?set_filter_structure=Y&structure_UF_DEPARTMENT=<идентификатор>` |
| Остальные классы | Пустая строка |

## Особенности

- Классы `User`, `SocnetGroup` и `Department` собирают адрес по идентификатору и не проверяют, есть ли участник. Для удаленного пользователя метод тоже возвращает адрес. Перед выводом ссылки проверьте участника методом [exists](exists.md).
- Класс `User` считает пользователем экстранета того, у кого не заполнено поле отделов `UF_DEPARTMENT`, если на сайте установлен модуль `extranet`. Если пользователя нет, поле тоже пустое, поэтому метод строит адрес по настройкам экстранета.
- Классы `User` и `SocnetGroup` читают настройки текущего сайта из константы `SITE_ID`. Вызывайте метод после подключения пролога, когда константа уже определена.

## Примеры

**Пример.** Код выводит адрес для группы пользователей с идентификатором `1` и, если установлен модуль `intranet`, для отдела с идентификатором `5`:

```php
<?php
use Bitrix\Main\Loader;
use Bitrix\Main\UI\AccessRights\Entity\Department;
use Bitrix\Main\UI\AccessRights\Entity\Group;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_export((new Group(1))->getUrl());
echo PHP_EOL;

if (Loader::includeModule('intranet'))
{
    echo (new Department(5))->getUrl();
}
```

Код выведет:

```text
''
/company/structure.php?set_filter_structure=Y&structure_UF_DEPARTMENT=5
```

## Смотрите также

- [AccessRightEntityInterface::getName](get-name.md)
- [AccessRightEntityInterface::getMetaData](get-meta-data.md)
