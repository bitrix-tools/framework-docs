---
title: Получить название права PermissionDictionary::getTitle
description: Статический метод PermissionDictionary::getTitle возвращает название права из языковой фразы с именем константы. Для права без языковой фразы метод возвращает пустую строку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `PermissionDictionary::getTitle` возвращает название права. Метод нужен, когда подсистеме прав требуется только название, без остальных полей описания.

Сигнатура метода в классе `Bitrix\Main\Access\Permission\PermissionDictionary`:

```php
public static function getTitle($permissionId): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| permissionId\* | `mixed` | Задает идентификатор права, то есть значение константы словаря. Тип не объявлен: идентификатор права — строка или целое число, как значение константы |

## Возвращаемое значение

Метод возвращает строку — название права из языковой фразы, имя которой совпадает с именем константы. Если права нет в списке [getList](get-list.md) или языковая фраза пустая, метод возвращает пустую строку.

## Особенности

- Перед чтением языковых фраз метод подключает их из файла класса защищенным методом `loadLoc`.
- Имя константы по идентификатору права метод получает защищенным `getName`. Если права нет в списке [getList](get-list.md), метод выходит до чтения языковой фразы.
- Если константа в словаре есть, а языковой фразы с таким именем нет, метод возвращает пустую строку.
- Метод [getPermission](get-permission.md) получает название тем же способом, поэтому отдельный вызов `getTitle` и поле `title` в описании права совпадают.
- Словарь модуля `sign` переопределяет метод: сначала ищет название по своему коду языковой фразы и только потом обращается к базовой реализации.

## Примеры

**Пример.** В примере объявлен словарь `DemoPermissionDictionary` с двумя правами: `DEMO_VIEW` и `DEMO_EDIT`. Языковая фраза объявлена только для первого права — в файле `lang/ru/<имя файла примера>.php`:

```php
<?php
$MESS['DEMO_VIEW'] = 'Просмотр демо-раздела';
```

Код запрашивает название для обоих прав. Название второго права выводится в квадратных скобках, чтобы была видна пустая строка:

```php
<?php
use Bitrix\Main\Access\Permission\PermissionDictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoPermissionDictionary extends PermissionDictionary
{
    public const DEMO_VIEW = 1;
    public const DEMO_EDIT = 2;
}

echo DemoPermissionDictionary::getTitle(DemoPermissionDictionary::DEMO_VIEW) . "\n";
echo '[' . DemoPermissionDictionary::getTitle(DemoPermissionDictionary::DEMO_EDIT) . ']' . "\n";
```

Код выведет:

```text
Просмотр демо-раздела
[]
```

## Смотрите также

- [PermissionDictionary](index.md)
- [PermissionDictionary::getPermission](get-permission.md)
- [PermissionDictionary::getList](get-list.md)
