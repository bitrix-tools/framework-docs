---
title: Изменить инфоблок CIBlock::Update
description: 'Метод CIBlock::Update изменяет поля инфоблока, его права и настройки. Отличия от Add, замена набора прав и поведение при ошибке.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::Update` изменяет инфоблок и возвращает признак успеха. Метод вызывают у объекта класса, а текст ошибки читают методом [getLastError](get-last-error.md). Метод изменяет только переданные ключи: значения по умолчанию, которые назначает [Add](add.md), здесь не применяются.

Сигнатура метода в классе `CIBlock`:

```php
function Update($ID, $arFields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает идентификатор изменяемого инфоблока. Метод приводит значение к числу |
| arFields\* | `array` | Задает поля, которые нужно изменить. Ключи описаны в разделе [Ключи массива полей](add.md#fields) |

Ключ `VERSION` метод отбрасывает: версию хранения свойств после создания инфоблока изменить нельзя.

### Ключи, которые метод обрабатывает иначе {#other-keys}

| Ключ | Описание |
| --- | --- |
| `PROPERTY_INDEX` | Значение, отличное от `Y` и от `I`, метод записывает как `N` в ключ `SECTION_PROPERTY`. Так отключается привязка свойств к разделам |
| `SECTION_PROPERTY` | Включает привязку свойств к разделам при любом значении, в том числе при `N` |

## Возвращаемое значение

Метод возвращает `true`, если изменения записаны, и `false`, если проверка полей не прошла или идентификатор не больше нуля. При идентификаторе не больше нуля метод выходит сразу: текст последней ошибки не меняется, событий и сброса кеша нет.

Текст ошибки метод сохраняет в свойстве объекта, его читают методом [getLastError](get-last-error.md). Массив полей метод принимает по значению, поэтому ключи `RESULT` и `RESULT_MESSAGE` вызывающий код не увидит: их получают только обработчики события `OnAfterIBlockUpdate`.

## Особенности

-  Ключ `GROUP_ID` заменяет весь набор прав простого режима. Прежние записи групп, которых нет в новом массиве, удаляются.

-  Смена режима прав удаляет прежние права. При переходе на расширенный режим метод очищает права простого режима, при переходе на простой режим удаляет все права расширенного режима.

-  Если в `FIELDS` передать не все поля, для непереданного поля метод сравнивает его обязательность со значением по умолчанию. Отличается — возвращает обязательность к умолчанию и очищает `DEFAULT_VALUE`, совпадает — запись не меняется. Например, передали только `NAME`, и обязательный `CODE` перестал быть обязательным. Записи полей, которых нет в списке известных, метод удаляет.

-  Внутри переданного поля недостающие ключи `DEFAULT_VALUE` метод берет из значений по умолчанию. Передали для `CODE` только `UNIQUE` — остальные настройки кода сбросились. Поэтому берите весь массив из `CIBlock::GetFields()` и меняйте в нем нужные ключи.

-  Событие `OnAfterIBlockUpdate` и сброс тега инфоблока выполняются и после ошибки проверки полей. Обработчик получает ключи `RESULT` и `RESULT_MESSAGE` в массиве полей.

-  Права пользователя метод не проверяет. Метод сбрасывает кеш инфоблока.

## Примеры

Модуль `iblock` уже подключен, в переменной `$iblockId` — идентификатор существующего инфоблока. Фрагмент меняет название инфоблока.

```php
$iblock = new CIBlock();

$updated = $iblock->Update($iblockId, [
    'NAME' => 'Новости компании',
]);

if (!$updated)
{
    throw new RuntimeException($iblock->getLastError());
}
```

### Изменить настройки одного поля

Пример создает инфоблок, берет текущие настройки полей методом `CIBlock::GetFields()`, делает символьный код обязательным и уникальным и передает весь массив обратно. Инфоблок удаляется в блоке `finally`.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = new CIBlock();
$iblockId = null;

try
{
    $iblockId = $iblock->Add([
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_update_fields',
        'IBLOCK_TYPE_ID' => 'news',
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException(strip_tags($iblock->getLastError()));
    }

    $fields = CIBlock::GetFields($iblockId);
    $fields['CODE']['IS_REQUIRED'] = 'Y';
    $fields['CODE']['DEFAULT_VALUE']['UNIQUE'] = 'Y';

    if (!$iblock->Update($iblockId, ['FIELDS' => $fields]))
    {
        throw new RuntimeException(strip_tags($iblock->getLastError()));
    }

    $fields = CIBlock::GetFields($iblockId);
    echo 'CODE IS_REQUIRED: ', $fields['CODE']['IS_REQUIRED'], PHP_EOL;
    echo 'CODE UNIQUE: ', $fields['CODE']['DEFAULT_VALUE']['UNIQUE'], PHP_EOL;
}
finally
{
    if ($iblockId)
    {
        CIBlock::Delete($iblockId);
    }
}
```

Код выведет:

```text
CODE IS_REQUIRED: Y
CODE UNIQUE: Y
```

### Изменить название временного инфоблока

Пример создает инфоблок с кодом `demo_update`, меняет его название и удаляет инфоблок в блоке `finally`.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = new CIBlock();
$iblockId = null;

try
{
    $iblockId = $iblock->Add([
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_update',
        'IBLOCK_TYPE_ID' => 'news',
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        echo 'Ошибка: ', strip_tags($iblock->getLastError()), PHP_EOL;

        return;
    }

    $updated = $iblock->Update($iblockId, ['NAME' => 'Демонстрационный инфоблок (изменен)']);

    if ($updated)
    {
        echo 'NAME: ', CIBlock::GetArrayByID($iblockId, 'NAME'), PHP_EOL;
    }
    else
    {
        echo 'Ошибка: ', strip_tags($iblock->getLastError()), PHP_EOL;
    }
}
finally
{
    if ($iblockId)
    {
        CIBlock::Delete($iblockId);
    }
}
```

Код выведет:

```text
NAME: Демонстрационный инфоблок (изменен)
```

## Смотрите также

- [Добавить инфоблок](add.md)
- [Удалить инфоблок](delete.md)
- [Заменить права групп](set-permission.md)
- [Изменить инфоблок](../../../modules/iblocks/setup.md#update-iblock)
