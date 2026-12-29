---
title: Получить операции текущего пользователя HighloadBlockRightsTable::getOperationsName
description: Метод HighloadBlockRightsTable::getOperationsName возвращает операции с записями Highload-блока, разрешенные текущему пользователю.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Метод `HighloadBlockRightsTable::getOperationsName` возвращает операции, которые правила доступа разрешают текущему пользователю. Вызывайте его перед чтением и изменением записей от имени пользователя.

Сигнатура метода в классе `Bitrix\Highloadblock\HighloadBlockRightsTable`:

```php
public static function getOperationsName($hlId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| hlId\* | `int`, `array` | Задает `ID` блока или массив `ID` нескольких блоков |

## Возвращаемое значение

Формат результата зависит от параметра:

| Что передано | Что возвращает | Если операций нет |
| --- | --- | --- |
| Число | Массив имен операций | `null` и предупреждение PHP об отсутствующем ключе массива |
| Массив | Массив вида `ID блока => массив имен операций` | В массиве нет ключа этого блока. Если операций нет ни для одного блока, массив пустой |

Имена операций:

- `hl_element_read` — чтение записей,
- `hl_element_write` — добавление и изменение записей,
- `hl_element_delete` — удаление записей.

## Особенности

- Передавайте массив даже для одного блока. Тогда отсутствие прав не вызовет предупреждение PHP.
- Метод учитывает только правила доступа. Для администратора без правила он не вернет операций, поэтому проверяйте администратора отдельно методом `$USER->IsAdmin()`.
- Операция повторяется в массиве, если ее дают несколько правил. Проверяйте операцию функцией `in_array`.
- Метод берет пользователя из глобальной переменной `$USER`. Если переменной нет, вызов завершится ошибкой PHP `Error`.

## Примеры

**Пример.** Код проверяет, может ли текущий пользователь изменять записи блока `Units`:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockRightsTable;
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$block = HighloadBlockTable::resolveHighloadblock('Units');

if ($block === null)
{
    throw new RuntimeException('Блок Units не найден');
}

$blockId = (int)$block['ID'];
$operations = HighloadBlockRightsTable::getOperationsName([$blockId])[$blockId] ?? [];

$canWrite = $USER->IsAdmin() || in_array('hl_element_write', $operations, true);

echo $canWrite ? 'Изменение разрешено' : 'Недостаточно прав';
```

## Смотрите также

- [Уровни доступа модуля](index.md#tasks)
- [Проверить права доступа](../../../modules/highloadblocks/events.md#check-access-permissions)
