---
title: Построить уникальный символьный код CIBlockElement::createMnemonicCode
description: 'Метод CIBlockElement::createMnemonicCode строит символьный код из названия и делает его уникальным, если уникальность включена в настройках поля CODE или в опциях.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockElement::createMnemonicCode` строит символьный код из названия элемента и при необходимости делает его уникальным в пределах инфоблока.

Сигнатура метода в классе `CIBlockElement`:

```php
public function createMnemonicCode(array $element, array $options = []): ?string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| element\* | `array` | Задает поля элемента. Обязательны `NAME` и `IBLOCK_ID`, ключ `ID` исключает сам элемент из проверки уникальности |
| options | `array` | Задает настройки транслитерации и ключ `CHECK_UNIQUE` со значением `Y`, который включает проверку уникальности. Ключ `CHECK_SIMILAR` со значением `Y` передается дальше и может вернуть `null` |

Настройки транслитерации перечислены в разделе [Опции транслитерации](generate-mnemonic-code.md#options).

## Возвращаемое значение

Метод возвращает строку символьного кода или `null`.

| Результат | Когда возвращается |
| --- | --- |
| Строка | Код построен |
| `null` | Название пустое, `ID` инфоблока не больше нуля, инфоблока нет или код не удалось построить |

## Особенности

-  Уникальность включается настройкой поля `CODE` с ключом `UNIQUE` равным `Y` или опцией `CHECK_UNIQUE` равным `Y`. Без них метод возвращает код без проверки занятости.

-  Опции метод передает дальше в [generateMnemonicCode](generate-mnemonic-code.md) и [getUniqueMnemonicCode](get-unique-mnemonic-code.md). Поэтому с опцией `'CHECK_SIMILAR' => 'Y'` он тоже может вернуть `null`: когда исходный код занят другим элементом и похожий код есть у самого элемента.

-  Код с суффиксом подбирает [getUniqueMnemonicCode](get-unique-mnemonic-code.md). Поэтому к занятому коду добавляется `_1`, `_2` и далее.

-  Ключ `ID` в параметре `element` исключает этот элемент из поиска. Так сохраняют код самого элемента при изменении.

-  Язык транслитерации и настройки поля `CODE` метод берет так же, как [generateMnemonicCode](generate-mnemonic-code.md).

## Примеры

Пример создает временный инфоблок с включенной транслитерацией, добавляет элемент с кодом `zimnyaya_kollektsiya` и строит код для нового элемента с тем же названием.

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
        'CODE' => 'demo_unique',
        'NAME' => 'Демонстрационный инфоблок',
        'WORKFLOW' => 'N',
        'FIELDS' => [
            'CODE' => [
                'DEFAULT_VALUE' => [
                    'TRANSLITERATION' => 'Y',
                    'TRANS_LEN' => 100,
                    'TRANS_CASE' => 'L',
                    'TRANS_SPACE' => '_',
                    'TRANS_OTHER' => '_',
                    'TRANS_EAT' => 'Y',
                    'USE_GOOGLE' => 'N',
                    'UNIQUE' => 'Y',
                ],
            ],
        ],
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    $element = new CIBlockElement();
    $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Зимняя коллекция',
        'CODE' => 'zimnyaya_kollektsiya',
    ]);

    echo 'Код при занятом названии: ', var_export($element->createMnemonicCode([
        'NAME' => 'Зимняя коллекция',
        'IBLOCK_ID' => $iblockId,
        'ID' => 0,
    ]), true), PHP_EOL;

    echo 'Пустое название: ', var_export($element->createMnemonicCode([
        'NAME' => '',
        'IBLOCK_ID' => $iblockId,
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
Код при занятом названии: 'zimnyaya_kollektsiya_1'
Пустое название: NULL
```

## Смотрите также

- [Построить символьный код из названия](generate-mnemonic-code.md)
- [Проверить занятость символьного кода](is-exists-mnemonic-code.md)
