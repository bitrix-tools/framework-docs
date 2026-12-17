---
title: Получить описание права PermissionDictionary::getPermission
description: Статический метод PermissionDictionary::getPermission возвращает описание права — идентификатор, тип, название и подсказку. Название и подсказку метод берет из языковых фраз класса словаря.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `PermissionDictionary::getPermission` возвращает описание права. Форма настроек прав строит из этого описания поля права, поэтому метод — основная точка, через которую подсистема прав получает название и подсказку.

Сигнатура метода в классе `Bitrix\Main\Access\Permission\PermissionDictionary`:

```php
public static function getPermission($permissionId): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| permissionId\* | `mixed` | Задает идентификатор права, то есть значение константы словаря. Тип не объявлен: идентификатор права — строка или целое число, как значение константы |

## Возвращаемое значение

Метод возвращает массив с ключами `id`, `type`, `title` и `hint`.

| Ключ | Тип | Описание |
| --- | --- | --- |
| `id` | `mixed` | Идентификатор права, переданный в параметре |
| `type` | `string` | Тип права. Всегда `toggler` — константа `TYPE_TOGGLER` |
| `title` | `string` | Название права из языковой фразы с именем константы |
| `hint` | `string` | Подсказка права из языковой фразы с префиксом `HINT_` |

Если права нет в списке [getList](get-list.md), метод возвращает массив с заполненными `id` и `type` и пустыми `title` и `hint`.

## Особенности

- Поле `type` метод заполняет константой `TYPE_TOGGLER` напрямую, а не через [getType](get-type.md). Переопределенный `getType` на описание права не влияет.
- Перед чтением языковых фраз метод подключает их из файла класса защищенным методом `loadLoc`: файл `lang/<язык>/<путь класса>.php` рядом с файлом класса.
- Название права метод ищет по имени константы: `Loc::getMessage($name)`. Имя константы метод получает защищенным `getName`.
- Подсказку метод ищет по двум ключам: сначала `HINT_<имя константы>`, затем `HINT_<имя константы>_MSGVER_1`. Второй ключ нужен для фраз, у которых изменился текст, но не изменилось имя константы.
- Если языковых фраз нет или они пустые, в полях `title` и `hint` остается пустая строка.

## Примеры

**Пример.** В примере объявлен словарь `DemoPermissionDictionary` с одним правом `DEMO_VIEW`. Название и подсказка права лежат в языковом файле рядом с файлом примера — `lang/ru/<имя файла примера>.php`:

```php
<?php
$MESS['DEMO_VIEW'] = 'Просмотр демо-раздела';
$MESS['HINT_DEMO_VIEW'] = 'Открывает демо-раздел на чтение';
```

Код запрашивает описание для права из словаря и для права, которого в словаре нет:

```php
<?php
use Bitrix\Main\Access\Permission\PermissionDictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoPermissionDictionary extends PermissionDictionary
{
    public const DEMO_VIEW = 1;
}

echo var_export(DemoPermissionDictionary::getPermission(DemoPermissionDictionary::DEMO_VIEW), true) . "\n\n";
echo var_export(DemoPermissionDictionary::getPermission('1.2'), true) . "\n";
```

Код выведет:

```text
array (
  'id' => 1,
  'type' => 'toggler',
  'title' => 'Просмотр демо-раздела',
  'hint' => 'Открывает демо-раздел на чтение',
)

array (
  'id' => '1.2',
  'type' => 'toggler',
  'title' => '',
  'hint' => '',
)
```

Для права `1.2` в словаре нет константы, поэтому `title` и `hint` пустые, а `id` и `type` заполнены.

## Смотрите также

- [PermissionDictionary](index.md)
- [PermissionDictionary::getTitle](get-title.md)
- [PermissionDictionary::getList](get-list.md)
