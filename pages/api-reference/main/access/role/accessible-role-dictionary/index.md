---
title: AccessibleRoleDictionary — интерфейс словаря ролей
description: Интерфейс Bitrix\Main\Access\Role\AccessibleRoleDictionary задает контракт словаря ролей модуля. Словарь отдает название роли по ее коду.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Role`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс описывает словарь ролей модуля: справочник, который по коду роли отдает ее название для интерфейса. Модуль объявляет роли константами, а интерфейс задает метод, которым класс словаря отвечает на запрос подсистемы доступа.

Готовая основа словаря — абстрактный класс [RoleDictionary](../role-dictionary/index.md). Он реализует интерфейс и берет названия ролей из языковых фраз модуля. Свой словарь пишут наследником этого класса, а интерфейс реализуют напрямую, только если нужна другая механика хранения названий.

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getRoleName](get-role-name.md) | Возвращает название роли по коду | |

## Реализации

| Класс | Описание |
| --- | --- |
| [RoleDictionary](../role-dictionary/index.md) | Абстрактная основа словаря: берет название роли из языковой фразы модуля |

## Примеры

**Пример.** Словарь ролей модуля `catalog` реализует интерфейс через базовый класс `RoleDictionary`. Код запрашивает названия двух ролей: объявленной в словаре и неизвестной словарю:

```php
<?php
use Bitrix\Catalog\Access\Role\RoleDictionary;
use Bitrix\Main\Access\Role\AccessibleRoleDictionary;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('catalog');

var_export(is_a(RoleDictionary::class, AccessibleRoleDictionary::class, true));
echo PHP_EOL;
echo RoleDictionary::getRoleName(RoleDictionary::ROLE_DIRECTOR), PHP_EOL;
echo RoleDictionary::getRoleName('CATALOG_ROLE_UNKNOWN'), PHP_EOL;
```

Код выведет:

```text
true
Руководитель
CATALOG_ROLE_UNKNOWN
```

## Смотрите также

- [RoleDictionary](../role-dictionary/index.md)
- [RoleDictionary::getRoleName](../role-dictionary/get-role-name.md)
