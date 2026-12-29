---
title: Получить свободный символьный код CIBlockElement::getUniqueMnemonicCode
description: 'Метод CIBlockElement::getUniqueMnemonicCode возвращает свободный символьный код или добавляет к занятому числовой суффикс. Опция CHECK_SIMILAR отсекает похожий код элемента.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockElement::getUniqueMnemonicCode` подбирает свободный символьный код в инфоблоке.

Сигнатура метода в классе `CIBlockElement`:

```php
public function getUniqueMnemonicCode(string $code, ?int $elementId, int $iblockId, array $options = []): ?string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает исходный символьный код |
| elementId | `int`, `null` | Задает `ID` элемента, который нужно исключить из поиска. `null` — искать среди всех элементов |
| iblockId\* | `int` | Задает `ID` инфоблока |
| options | `array` | Задает опции подбора. Ключ `CHECK_SIMILAR` со значением `Y` отсекает код, похожий на код самого элемента |

## Возвращаемое значение

Метод возвращает символьный код, свободный код без изменений или код с числовым суффиксом.

| Результат | Когда возвращается |
| --- | --- |
| Исходный код | Код свободен |
| Код с суффиксом | Код занят. Метод добавляет `_1`, `_2` и далее до первого свободного |
| `null` | `ID` инфоблока не больше нуля или включена опция `CHECK_SIMILAR`, а похожий код уже у самого элемента |
| Пустая строка | Передан пустой код |

## Особенности

-  Для пустого кода метод возвращает пустую строку. Внутри он возвращает `false`, но объявленный тип `?string` приводит значение к `''`. Проверяйте результат до подстановки в поле.

-  Занятость кода метод проверяет через [isExistsMnemonicCode](is-exists-mnemonic-code.md). Поэтому копии документооборота не учитываются.

-  Суффикс метод подбирает по всем кодам, которые начинаются с исходного. Если занят код `demo_element`, при свободном `demo_element_1` метод вернет `demo_element_1`.

-  Опция `CHECK_SIMILAR` работает, только когда исходный код занят другим элементом и среди найденных похожих кодов есть код самого элемента. Тогда метод возвращает `null`, чтобы вызывающий код не перезаписал символьный код элемента похожим.

## Примеры

Пример создает временный инфоблок с двумя элементами и подбирает код для свободного и занятого значений.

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
        'CODE' => 'demo_free_code',
        'NAME' => 'Демонстрационный инфоблок',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    $element = new CIBlockElement();
    $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Зимняя коллекция',
        'CODE' => 'winter_collection',
    ]);
    $secondId = $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Летняя коллекция',
        'CODE' => 'winter_collection_1',
    ]);

    echo 'Свободный код: ', var_export($element->getUniqueMnemonicCode('summer_sale', null, $iblockId), true), PHP_EOL;
    echo 'Занятый код: ', var_export($element->getUniqueMnemonicCode('winter_collection', null, $iblockId), true), PHP_EOL;
    echo 'Свой похожий код: ', var_export($element->getUniqueMnemonicCode('winter_collection', (int)$secondId, $iblockId, [
        'CHECK_SIMILAR' => 'Y',
    ]), true), PHP_EOL;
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
Свободный код: 'summer_sale'
Занятый код: 'winter_collection_2'
Свой похожий код: NULL
```

## Смотрите также

- [Проверить занятость символьного кода](is-exists-mnemonic-code.md)
- [Построить уникальный символьный код](create-mnemonic-code.md)
