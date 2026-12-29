---
title: Удалить Highload-блок HighloadBlockTable::delete
description: Метод HighloadBlockTable::delete удаляет Highload-блок вместе с записями, файлами, пользовательскими полями, названиями и правами доступа.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

{% note warning "" %}

Метод удаляет все записи блока и связанные файлы без возможности восстановления. Перед вызовом сделайте резервную копию данных.

{% endnote %}

Метод `HighloadBlockTable::delete` удаляет блок и все, что с ним связано:

- таблицу записей и таблицы множественных полей,
- файлы из полей с базовым типом `file`,
- пользовательские поля блока и варианты полей-списков,
- названия блока на языках сайта,
- права доступа к блоку.

Сигнатура метода в классе `Bitrix\Highloadblock\HighloadBlockTable`:

```php
public static function delete($primary)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primary\* | `int` | Задает `ID` блока |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\ORM\Data\DeleteResult`. Метод `isSuccess` возвращает `true`, если блок удален. Если обработчик события `OnBeforeDelete` вернул ошибку, блок остается, а ошибка попадает в результат.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Не задан `ID` блока |
| `Bitrix\Main\SystemException` | ORM-описание записей устарело, в нем нет файлового поля, добавленного в этом же запросе |
| `Bitrix\Main\DB\SqlQueryException` | Блока с таким `ID` нет или база данных отклонила запрос |

## Особенности

- Если в текущем запросе вы добавили в блок файловое поле, перед удалением вызовите [compileEntity](compile-entity.md) с аргументом `force`, равным `true`. Иначе метод может удалить описание блока и прерваться с исключением, а таблица записей и пользовательские поля останутся.
- Метод удаляет записи вместе с таблицей. События удаления отдельных записей не вызываются.
- Метод не проверяет, используется ли блок в свойствах инфоблоков типа Справочник и в полях-привязках других блоков. Найдите такие связи до удаления, порядок описан в статье [Связи и справочники на Highload-блоках](../../../modules/highloadblocks/relations-and-directories.md).

## Примеры

**Пример.** Код находит блок `Units` по имени и удаляет его. Проверка перед вызовом защищает от исключения, если блока нет:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$block = HighloadBlockTable::resolveHighloadblock('Units');

if ($block === null)
{
    throw new RuntimeException('Блок Units не найден');
}

$result = HighloadBlockTable::delete((int)$block['ID']);

if ($result->isSuccess())
{
    echo 'Блок удален';
}
else
{
    echo implode(PHP_EOL, $result->getErrorMessages());
}
```

## Смотрите также

- [HighloadBlockTable::add](add.md)
- [DataManager::delete](../data-manager/delete.md)
