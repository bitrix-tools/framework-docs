---
title: Получить название роли AccessibleRoleDictionary::getRoleName
description: Метод AccessibleRoleDictionary::getRoleName возвращает название роли по ее коду. Если языковой фразы для кода нет, словарь возвращает сам код.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleRoleDictionary::getRoleName` возвращает название роли по коду. Название показывают в интерфейсе настроек прав, поэтому его берут из языковых фраз модуля.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\Role\AccessibleRoleDictionary`:

```php
public static function getRoleName(string $code): string;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Код роли, то есть значение константы словаря. Для базового класса [RoleDictionary](../role-dictionary/index.md) это же значение служит именем языковой фразы |

## Возвращаемое значение

Метод возвращает строку — название роли. Если языковой фразы для кода нет, метод возвращает сам код.

## Особенности

- Базовая реализация в классе [RoleDictionary](../role-dictionary/index.md) сначала подключает языковые фразы из файла класса, затем читает фразу с именем, равным коду роли.
- Код роли не проверяется по списку ролей: метод не ищет константу в словаре. Неизвестный код возвращается как есть.
- Метод статический, поэтому словарь вызывают по имени класса, без создания объекта.

## Примеры

**Пример.** Код запрашивает название роли `CATALOG_ROLE_STOCKMAN` модуля `catalog` и название роли с кодом, которого нет в языковых фразах:

```php
<?php
use Bitrix\Catalog\Access\Role\RoleDictionary;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('catalog');

echo RoleDictionary::getRoleName(RoleDictionary::ROLE_STOCKMAN), PHP_EOL;
echo RoleDictionary::getRoleName('CATALOG_ROLE_UNKNOWN'), PHP_EOL;
```

Код выведет:

```text
Кладовщик
CATALOG_ROLE_UNKNOWN
```

## Смотрите также

- [AccessibleRoleDictionary](index.md)
- [RoleDictionary::getRoleName](../role-dictionary/get-role-name.md)
- [RoleUtil](../role-util/index.md)
