---
title: Изменить элемент CIBlockElement::Update
description: 'Метод CIBlockElement::Update меняет переданные поля элемента. Непустой PROPERTY_VALUES удаляет непереданные нефайловые свойства, IBLOCK_ID сменить нельзя.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockElement::Update` изменяет поля элемента. Меняются только те поля, которые переданы в параметре `arFields`.

Сигнатура метода в классе `CIBlockElement`:

```php
public function Update($ID, $arFields, $bWorkFlow=false, $bUpdateSearch=true, $bResizePictures=false, $bCheckDiskQuota=true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает `ID` элемента |
| arFields\* | `array` | Задает поля элемента и значения свойств. Поля перечислены в разделе [Поля элемента](add.md#fields) |
| bWorkFlow | `bool` | Задает запись через документооборот. Работает, только если документооборот включен в инфоблоке |
| bUpdateSearch | `bool` | Задает обновление поискового индекса. По умолчанию — `true` |
| bResizePictures | `bool` | Задает уменьшение картинок до размеров из настроек инфоблока |
| bCheckDiskQuota | `bool` | Задает проверку квоты дискового пространства сайта при загрузке файлов. По умолчанию — `true` |

## Возвращаемое значение

Метод возвращает `true`, если элемент изменен, и `false`, если запись не прошла. Запись не проходит, когда элемента нет, ее отменил обработчик события или проверка полей нашла ошибку: пустое название, неверная дата, занятый символьный код, незаполненное обязательное поле, ошибка картинки. Текст ошибки читают методом [getLastError](get-last-error.md).

## Особенности

-  Непустой `PROPERTY_VALUES` удаляет значения всех непереданных активных нефайловых свойств. Пустой массив `PROPERTY_VALUES` ничего не меняет. Это главная причина потери данных: чтобы сохранить значения свойств, передайте их полный набор.

-  Метод меняет только переданные поля. Поля, которых нет в `arFields`, остаются прежними.

-  Сменить `IBLOCK_ID` нельзя. Метод подставляет текущий инфоблок элемента.

-  `MODIFIED_BY` метод сам не заполняет. Автора изменения передают в `arFields`.

-  Значение `'IBLOCK_SECTION' => false` отвязывает элемент от всех разделов. Значение `'TIMESTAMP_X' => false` сохраняет дату изменения без обновления.

-  Картинку удаляют значением `['del' => 'Y']` в поле картинки. Значения свойств передают в том же формате, что и в `Add`, — таблица в разделе [Значения свойств](add.md#property-values).

-  Новые файлы множественного свойства метод добавляет к прежним, а не заменяет их. Так `Update` отличается от [SetPropertyValuesEx](set-property-values-ex.md), который прежние файлы удаляет.

-  Для несуществующего элемента метод возвращает `false` и не меняет `LAST_ERROR`. В тексте может остаться сообщение от прошлого вызова того же объекта.

-  Метод вызывает события `OnStartIBlockElementUpdate`, `OnBeforeIBlockElementUpdate`, `OnIBlockElementUpdate` и `OnAfterIBlockElementUpdate`. Отменить запись может `OnBeforeIBlockElementUpdate`. Событие `OnAfterIBlockElementUpdate` вызывается и после ошибки.

## Примеры

Примеры меняют поля существующего элемента и элемента во временном инфоблоке.

### Изменить название элемента

Пример меняет название существующего элемента. Модуль `iblock` уже подключен, в переменной `$elementId` лежит `ID` элемента.

```php
$element = new CIBlockElement();

$updated = $element->Update($elementId, [
    'NAME' => 'Новая коллекция: зима',
]);

if (!$updated)
{
    throw new RuntimeException($element->getLastError());
}
```

Метод возвращает `true`, если запись прошла, и `false`, если нет. Поля, которых нет в массиве, остаются прежними.

### Создать временный инфоблок и изменить элемент

Пример создает временный инфоблок с элементом, меняет название и пробует изменить несуществующий элемент.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 0;

try
{
    $iblock = new CIBlock();
    $iblockId = $iblock->Add([
        'IBLOCK_TYPE_ID' => 'news',
        'SITE_ID' => 's1',
        'CODE' => 'demo_update',
        'NAME' => 'Демонстрационный инфоблок',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    $element = new CIBlockElement();
    $elementId = $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Коллекция до правки',
        'CODE' => 'demo_update_element',
    ]);

    if (!$elementId)
    {
        throw new RuntimeException($element->getLastError());
    }

    $updated = $element->Update($elementId, ['NAME' => 'Коллекция после правки']);
    echo 'Элемент обновлен: ', var_export($updated, true), PHP_EOL;

    $row = CIBlockElement::GetByID($elementId)->Fetch();
    echo 'NAME: ', $row['NAME'], PHP_EOL;

    $missing = $element->Update(999999999, ['NAME' => 'Нет такого элемента']);
    echo 'Элемент не найден: ', var_export($missing, true), PHP_EOL;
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
Элемент обновлен: true
NAME: Коллекция после правки
Элемент не найден: false
```

## Смотрите также

- [Поля элемента](add.md#fields)
- [Изменить элемент](../../../modules/iblocks/elements.md#update-element)
- [Перенести элемент в другой раздел](../../../modules/iblocks/elements.md#move-to-section)
