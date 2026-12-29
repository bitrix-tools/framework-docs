---
title: Получить идентификатор для пользовательских полей HighloadBlockTable::compileEntityId
description: Метод HighloadBlockTable::compileEntityId возвращает строку вида HLBLOCK_5, по которой к Highload-блоку привязаны пользовательские поля.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Метод `HighloadBlockTable::compileEntityId` возвращает идентификатор, по которому к блоку привязаны пользовательские поля. Передайте его в ключе `ENTITY_ID`, когда добавляете или ищете поля классом `CUserTypeEntity`.

Сигнатура метода в классе `Bitrix\Highloadblock\HighloadBlockTable`:

```php
public static function compileEntityId($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `int`, `string` | Задает `ID` блока |

## Возвращаемое значение

Метод возвращает строку `HLBLOCK_<ID>`, например `HLBLOCK_5`. Метод не проверяет, что блок с таким `ID` существует.

## Примеры

**Пример.** Код добавляет в блок `Units` строковое поле `UF_SYMBOL`:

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

$fieldId = (new CUserTypeEntity())->Add([
    'ENTITY_ID' => HighloadBlockTable::compileEntityId($block['ID']),
    'FIELD_NAME' => 'UF_SYMBOL',
    'USER_TYPE_ID' => 'string',
    'MULTIPLE' => 'N',
    'MANDATORY' => 'N',
]);

if ($fieldId)
{
    echo 'Поле добавлено';
}
else
{
    $exception = $APPLICATION->GetException();
    echo $exception ? $exception->GetString() : 'Не удалось добавить поле';
}
```

## Смотрите также

- [HighloadBlockTable::compileEntity](compile-entity.md)
- [Пользовательские поля](../../../cms-basics/userfields.md)
