---
title: Проверить набор прав с учетом предков PermissionDictionary::recursiveValidatePermission
description: Статический метод PermissionDictionary::recursiveValidatePermission проверяет право в наборе с учетом всех предков. Право считается согласованным, если оно само не выдано или выданы все его предки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `PermissionDictionary::recursiveValidatePermission` проверяет право в наборе прав с учетом предков. Метод проходит вверх по цепочке предков и возвращает признак того, что набор не противоречит вложенности прав.

Сигнатура метода в классе `Bitrix\Main\Access\Permission\PermissionDictionary`:

```php
public static function recursiveValidatePermission(array $permissions, $id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| permissions\* | `array` | Задает набор прав в виде `идентификатор права => значение` |
| id\* | `mixed` | Задает идентификатор проверяемого права. Тип не объявлен: идентификатор права — строка или целое число, как значение константы |

## Возвращаемое значение

Метод возвращает `true`, если право согласовано с набором, и `false`, если нет.

| Условие | Результат |
| --- | --- |
| Права нет в наборе | `false` |
| Значение права равно `VALUE_NO` | `true` |
| У права нет предка, то есть это право верхнего уровня | `true` |
| Предка нет в наборе | `false` |
| Значение предка равно `VALUE_NO` | `false` |
| Иначе | Результат проверки предка |

## Особенности

- Метод объявлен без типа возвращаемого значения.
- Метод проверяет только цепочку предков в переданном наборе. Наличие права в словаре модуля он не проверяет: словарь в метод не передается.
- Значение права метод сравнивает нестрого, с константой `VALUE_NO`.
- Значение `VALUE_YES` у предка не останавливает проверку: метод поднимается выше, пока не дойдет до права верхнего уровня.
- Цепочку предков метод строит методом [getParentsPath](get-parents-path.md) и вызывает себя для каждого предка.
- Защищенный метод `RoleUtil::validatePermissions` перед сохранением прав роли вызывает `recursiveValidatePermission` для первого права набора. `return` в нем стоит внутри `foreach`, поэтому проверка останавливается на первом праве.

## Примеры

**Пример.** В примере задан набор из семи прав и проверяется шесть идентификаторов:

```php
<?php
use Bitrix\Main\Access\Permission\PermissionDictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$permissions = [
    '1' => PermissionDictionary::VALUE_YES,
    '1.1' => PermissionDictionary::VALUE_YES,
    '1.2' => PermissionDictionary::VALUE_NO,
    '1.2.1' => PermissionDictionary::VALUE_YES,
    '2' => PermissionDictionary::VALUE_NO,
    '2.1' => PermissionDictionary::VALUE_YES,
    '3.1' => PermissionDictionary::VALUE_YES,
];

$ids = ['1.1', '1.2.1', '2.1', '3.1', '4', '2'];
foreach ($ids as $id)
{
    $result = PermissionDictionary::recursiveValidatePermission($permissions, $id);
    echo $id . ': ' . var_export($result, true) . "\n";
}
```

Код выведет:

```text
1.1: true
1.2.1: false
2.1: false
3.1: false
4: false
2: true
```

Право `1.1` выдано вместе с предком `1`, поэтому проверка проходит. Право `1.2.1` выдано, а его предок `1.2` запрещен. У права `3.1` предка `3` нет в наборе. Права `4` в наборе нет. Право `2` запрещено, поэтому проверка проходит.

## Смотрите также

- [PermissionDictionary](index.md)
- [PermissionDictionary::getParentsPath](get-parents-path.md)
- [RoleUtil](../../role/role-util/index.md)
