---
title: Получить название права AccessiblePermissionDictionary::getTitle
description: Метод AccessiblePermissionDictionary::getTitle возвращает название права для интерфейса настроек. Словарь берет название из языковой фразы, имя которой совпадает с именем константы права.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessiblePermissionDictionary::getTitle` возвращает название права. Название видят пользователи в форме настроек прав, поэтому его берут из языковых фраз модуля.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\Permission\AccessiblePermissionDictionary`:

```php
public static function getTitle($permissionId): string;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| permissionId\* | `mixed` | Задает идентификатор права, то есть значение константы словаря. Тип не объявлен: идентификатор права — строка или целое число, как значение константы |

## Возвращаемое значение

Метод возвращает строку — название права. Если языковой фразы для права нет, метод возвращает пустую строку.

## Особенности

- Базовая реализация в классе [PermissionDictionary](../permission-dictionary/index.md) сначала подключает языковые фразы из файла класса, затем находит имя константы по идентификатору права и читает фразу с этим именем.
- Если права нет в списке [getList](../permission-dictionary/get-list.md), метод возвращает пустую строку, не читая языковые фразы.
- Название права и поле `title` в описании права, которое отдает [getPermission](../permission-dictionary/get-permission.md), совпадают: оба берутся из одной языковой фразы.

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

- [AccessiblePermissionDictionary](index.md)
- [PermissionDictionary::getTitle](../permission-dictionary/get-title.md)
