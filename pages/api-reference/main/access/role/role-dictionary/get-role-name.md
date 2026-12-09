---
title: Получить название роли RoleDictionary::getRoleName
description: Статический метод RoleDictionary::getRoleName возвращает название роли на языке интерфейса по коду языковой фразы. Если фразы нет, метод возвращает код без изменений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `RoleDictionary::getRoleName` возвращает название роли на языке интерфейса. Модули вызывают метод, когда показывают список ролей. Системная роль хранит в поле `NAME` код языковой фразы, а роль, которую создал пользователь, — готовое название.

Сигнатура метода в классе `Bitrix\Main\Access\Role\RoleDictionary`:

```php
public static function getRoleName(string $code): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает код роли, например значение поля `NAME` роли |

## Возвращаемое значение

Метод возвращает текст языковой фразы с кодом `code` на языке интерфейса. Если фразы нет, она пустая или равна `'0'`, метод возвращает `code` без изменений.

## Особенности

- Вызывайте метод у наследника, потому что метод подключает языковой файл того класса, у которого его вызвали. Метод регистрирует файл в классе `Bitrix\Main\Localization\Loc` один раз для каждого класса, а `Loc` читает файл при первом обращении к фразе, которой еще нет среди загруженных.
- Метод ищет фразу среди всех загруженных и зарегистрированных языковых файлов, а не только в файле словаря. Если название роли, которую создал пользователь, совпадет с кодом другой фразы, метод вернет текст этой фразы.
- Наследник модуля `humanresources` переопределяет метод. Для кода `HUMAN_RESOURCES_ROLE_ADMIN` его версия возвращает текст фразы `HUMAN_RESOURCES_ROLE_STRUCTURE_ADMIN`.

## Примеры

**Пример.** Код получает название системной роли модуля `catalog` по ее коду и передает в метод название роли, которое задал пользователь:

```php
<?php
use Bitrix\Catalog\Access\Role\RoleDictionary;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

if (Loader::includeModule('catalog'))
{
    echo RoleDictionary::getRoleName(RoleDictionary::ROLE_DIRECTOR) . "\n";
    echo RoleDictionary::getRoleName('Editors');
}
```

На установке с русским языком интерфейса код выведет:

```text
Руководитель
Editors
```

Для названия `Editors` языковой фразы нет, поэтому метод вернул его без изменений.

## Смотрите также

- [RoleDictionary](index.md)
- [RoleUtil::updateTitle](../role-util/update-title.md)
- [RoleUtil::getRoles](../role-util/get-roles.md)
- [AccessRoleTable](../access-role-table/index.md)
