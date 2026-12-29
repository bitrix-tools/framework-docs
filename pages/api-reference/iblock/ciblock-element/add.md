---
title: Добавить элемент CIBlockElement::Add
description: 'Метод CIBlockElement::Add создает элемент инфоблока и возвращает его идентификатор. Права не проверяет, обязательность свойств проверяет только для переданных значений.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockElement::Add` создает элемент инфоблока и возвращает идентификатор нового элемента.

Сигнатура метода в классе `CIBlockElement`:

```php
public function Add($arFields, $bWorkFlow=false, $bUpdateSearch=true, $bResizePictures=false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| arFields\* | `array` | Задает поля элемента и значения свойств |
| bWorkFlow | `bool` | Задает запись через документооборот. Работает, только если документооборот включен в инфоблоке |
| bUpdateSearch | `bool` | Задает обновление поискового индекса. По умолчанию — `true` |
| bResizePictures | `bool` | Задает уменьшение картинок до размеров из настроек инфоблока |

### Поля элемента {#fields}

Метод принимает поля элемента и служебные ключи. Обязательны `NAME` и существующий `IBLOCK_ID`. Кроме них, обязательными могут быть поля, которые отмечены обязательными в настройках инфоблока.

| Ключ | Описание |
| --- | --- |
| `IBLOCK_ID` | Задает `ID` инфоблока. Инфоблок должен существовать |
| `NAME` | Задает название элемента |
| `ACTIVE` | Задает активность. Значение, не равное `Y`, метод записывает как `N` |
| `ACTIVE_FROM`, `ACTIVE_TO` | Задают начало и конец активности. Метод также принимает их под именами `DATE_ACTIVE_FROM` и `DATE_ACTIVE_TO` |
| `SORT` | Задает индекс сортировки |
| `CODE` | Задает символьный код. Уникальность проверяется, только если она включена в настройках поля |
| `XML_ID`, `EXTERNAL_ID` | Задают внешний код. Это два имени одного поля |
| `TAGS` | Задает теги |
| `PREVIEW_TEXT`, `PREVIEW_TEXT_TYPE` | Задают текст анонса и его тип. Тип, не равный `html`, метод записывает как `text` |
| `DETAIL_TEXT`, `DETAIL_TEXT_TYPE` | Задают детальный текст и его тип. Тип, не равный `html`, метод записывает как `text` |
| `PREVIEW_PICTURE`, `DETAIL_PICTURE` | Задают картинки массивом `CFile::MakeFileArray()` |
| `IBLOCK_SECTION_ID` | Задает основной раздел. Раздел привязывается и без `IBLOCK_SECTION` |
| `IBLOCK_SECTION` | Задает массив разделов элемента |
| `PROPERTY_VALUES` | Задает значения свойств. Ключ — код или `ID` свойства |
| `RIGHTS` | Задает права на элемент. Работает в расширенном режиме прав |
| `CREATED_BY`, `MODIFIED_BY` | Задают автора и автора изменения. Без них метод записывает текущего пользователя |
| `IPROPERTY_TEMPLATES` | Задает SEO-шаблоны элемента |

Даты в полях активности передают в полном формате сайта. При другом формате метод вернет `false` и запишет ошибку.

### Значения свойств {#property-values}

Значения свойств передают в ключе `PROPERTY_VALUES`. Ключ — символьный код или `ID` свойства, значение зависит от типа свойства.

| Тип свойства | Что передать | Пример |
| --- | --- | --- |
| Строка | Текст | `'Пресс-служба'` |
| Число | Число | `1200` |
| Список | `ID` варианта списка | `12` |
| Файл | Массив `CFile::MakeFileArray()` | `CFile::MakeFileArray($_SERVER['DOCUMENT_ROOT'] . '/upload/photo.jpg')` |
| Привязка к элементам | `ID` элемента | `145` |
| Привязка к разделам | `ID` раздела | `7` |
| HTML | Массив `TEXT` и `TYPE` внутри ключа `VALUE` | `[['VALUE' => ['TEXT' => '<p>Текст</p>', 'TYPE' => 'HTML']]]` |
| Справочник | Значение `UF_XML_ID` | `'blue'` |
| Дата | Дата в формате сайта | `'31.12.2026'` |
| Дата и время | Дата и время в формате сайта | `'31.12.2026 23:59:59'` |
| Множественное свойство | Массив значений в том же формате | `['хлопок', 'лен']` |
| Свойство с описанием | Массив с ключами `VALUE` и `DESCRIPTION` | `['VALUE' => 'Пресс-служба', 'DESCRIPTION' => 'Автор текста']` |

`TYPE` принимает два значения: `HTML` и `TEXT`. Неизвестное значение метод заменяет на `HTML`. Если передать `TEXT` и `TYPE` напрямую, без ключа `VALUE` и без списка, метод принимает их за два отдельных значения. У множественного свойства появится лишнее значение с текстом `HTML`. Оборачивайте такой массив в `VALUE`, как в таблице.

Для списка передают `ID` варианта, а не его текст. Текст метод молча отбрасывает, и свойство остается пустым. `ID` варианта по внешнему коду возвращает `CIBlockPropertyEnum::GetList`:

```php
$variant = CIBlockPropertyEnum::GetList([], ['PROPERTY_ID' => $propertyId, 'XML_ID' => 'wool'])->Fetch();
if (!$variant)
{
    throw new RuntimeException('Вариант списка не найден');
}

$variantId = (int)$variant['ID'];
```

Формат значений в классическом API отличается от ORM:

| Тип | ORM | Классический API |
| --- | --- | --- |
| HTML | Сериализованная строка | Массив `TEXT` и `TYPE` внутри ключа `VALUE`, без `serialize()` |
| Файл | `ID` сохраненного файла | Массив `CFile::MakeFileArray()`, метод сам сохраняет файл |
| Дата | Только `Y-m-d` или `Y-m-d H:i:s` | Формат сайта или внутренний формат, метод преобразует сам |

Подробнее о значениях свойств — в статье [Значения свойств элементов](../../../modules/iblocks/property-values.md#value-by-type).

## Возвращаемое значение

Метод возвращает идентификатор созданного элемента или `false`, если элемент не создан. Текст ошибки читают методом [getLastError](get-last-error.md).

## Особенности

-  Метод проверяет обязательность только тех свойств, которые есть в `PROPERTY_VALUES`. Если обязательное свойство не передать совсем, элемент создастся без ошибки, а пустое значение переданного обязательного свойства запись не пропустит.

-  Кроме `NAME` и `IBLOCK_ID`, метод проверяет настройки полей инфоблока. Поле, отмеченное обязательным в настройках, без значения тоже дает ошибку.

-  Права пользователя метод не проверяет. Проверку прав выполняет вызывающий код, например компонент.

-  Если `XML_ID` не передан, метод записывает в него `ID` созданного элемента.

-  `IBLOCK_SECTION_ID` привязывает элемент к разделу и без массива `IBLOCK_SECTION`. Если такого раздела нет среди разделов из `IBLOCK_SECTION`, метод его отбрасывает. Раздел чужого инфоблока он молча пропускает.

-  Метод вызывает события `OnStartIBlockElementAdd`, `OnBeforeIBlockElementAdd`, `OnIBlockElementAdd` и `OnAfterIBlockElementAdd`. Отменить запись может `OnBeforeIBlockElementAdd`. Событие `OnAfterIBlockElementAdd` вызывается и после ошибки, итог обработчик получает в `RESULT` и `RESULT_MESSAGE`. Порядок событий описан в разделе [Какие события вызывает запись](../../../modules/iblocks/events.md#which-events).

-  Ключи `RESULT` и `RESULT_MESSAGE` видит только обработчик события. Массив полей передается по значению, поэтому вызывающий код этих ключей не получит.

## Примеры

Примеры показывают добавление элемента в готовый инфоблок и в инфоблок, созданный в том же скрипте.

### Добавить элемент в готовый инфоблок

Пример добавляет элемент в существующий инфоблок. Модуль `iblock` уже подключен, в переменной `$iblockId` лежит `ID` инфоблока, в инфоблоке есть свойство `AUTHOR`.

```php
$element = new CIBlockElement();

$elementId = $element->Add([
    'IBLOCK_ID' => $iblockId,
    'NAME' => 'Новая коллекция',
    'CODE' => 'new-collection',
    'ACTIVE' => 'Y',
    'PREVIEW_TEXT' => 'Коллекция уже в магазинах',
    'PROPERTY_VALUES' => [
        'AUTHOR' => 'Пресс-служба',
    ],
]);

if (!$elementId)
{
    throw new RuntimeException($element->getLastError());
}
```

Метод возвращает `ID` нового элемента. Если элемент не создан, `Add` возвращает `false`, а причину отдает [getLastError](get-last-error.md).

### Создать временный инфоблок и элемент

Пример создает временный инфоблок со свойствами и добавляет элементы. В конце он добавляет элемент без обязательного свойства и с пустым обязательным свойством.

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
        'CODE' => 'demo_add',
        'NAME' => 'Демонстрационный инфоблок',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    $property = new CIBlockProperty();
    $property->Add([
        'IBLOCK_ID' => $iblockId,
        'CODE' => 'AUTHOR',
        'NAME' => 'Автор',
        'PROPERTY_TYPE' => 'S',
    ]);
    $property->Add([
        'IBLOCK_ID' => $iblockId,
        'CODE' => 'SOURCE',
        'NAME' => 'Источник',
        'PROPERTY_TYPE' => 'S',
        'IS_REQUIRED' => 'Y',
    ]);

    $element = new CIBlockElement();
    $elementId = $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Куртка из коллекции',
        'CODE' => 'demo_element',
        'ACTIVE' => 'N',
        'PROPERTY_VALUES' => [
            'AUTHOR' => 'Пресс-служба',
        ],
    ]);

    if (!$elementId)
    {
        throw new RuntimeException($element->getLastError());
    }

    $row = CIBlockElement::GetByID($elementId)->Fetch();
    echo 'NAME: ', $row['NAME'], PHP_EOL;
    echo 'ACTIVE: ', $row['ACTIVE'], PHP_EOL;
    echo 'CODE: ', $row['CODE'], PHP_EOL;

    $result = CIBlockElement::GetProperty($iblockId, $elementId, ['sort' => 'asc'], ['CODE' => 'AUTHOR']);
    echo 'AUTHOR: ', $result->Fetch()['VALUE'], PHP_EOL;

    $withoutRequired = $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Новость без рубрики',
    ]);
    echo 'Создан без обязательного свойства: ', var_export($withoutRequired > 0, true), PHP_EOL;

    $emptyRequired = $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Новость с пустой рубрикой',
        'PROPERTY_VALUES' => ['SOURCE' => ''],
    ]);
    echo 'Создан с пустым обязательным свойством: ', var_export($emptyRequired > 0, true), PHP_EOL;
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
NAME: Куртка из коллекции
ACTIVE: N
CODE: demo_element
AUTHOR: Пресс-служба
Создан без обязательного свойства: true
Создан с пустым обязательным свойством: false
```

## Смотрите также

- [Подготовить поля](../../../modules/iblocks/elements.md#prepare-fields)
- [Добавить картинки](../../../modules/iblocks/elements.md#add-pictures)
- [Изменить элемент](update.md)
- [Получить текст последней ошибки](get-last-error.md)
