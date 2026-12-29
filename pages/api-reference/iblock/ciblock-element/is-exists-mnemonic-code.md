---
title: Проверить занятость символьного кода CIBlockElement::isExistsMnemonicCode
description: 'Метод CIBlockElement::isExistsMnemonicCode проверяет, занят ли символьный код в инфоблоке. Копии документооборота не учитываются, пустой код метод не ищет.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockElement::isExistsMnemonicCode` проверяет, есть ли в инфоблоке элемент с переданным символьным кодом.

Сигнатура метода в классе `CIBlockElement`:

```php
public function isExistsMnemonicCode(string $code, ?int $elementId, int $iblockId): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает проверяемый символьный код |
| elementId | `int`, `null` | Задает `ID` элемента, который нужно исключить из поиска. `null` — искать среди всех элементов |
| iblockId\* | `int` | Задает `ID` инфоблока, в котором идет поиск |

## Возвращаемое значение

Метод возвращает `true`, если код занят другим элементом, и `false`, если код свободен.

## Особенности

-  Пустой код метод не ищет и сразу возвращает `false`.

-  Элемент с `ID` из параметра `elementId` исключается из поиска. Так проверяют код самого элемента при изменении. Значение `null` означает поиск среди всех элементов.

-  Копии документооборота в поиске не участвуют. Метод строит ORM-фильтр через [getPublicElementsOrmFilter](get-public-elements-orm-filter.md), а тот отбирает записи с `WF_STATUS_ID` равным `1` и `WF_PARENT_ELEMENT_ID` равным `null`.

-  Метод сравнивает код целиком. Символы `%` и `_` в коде не работают как маска, потому что сравнение идет по ключу `=CODE`.

## Примеры

Пример создает временный инфоблок и элемент с кодом `winter_collection`, затем проверяет занятость кода.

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
        'CODE' => 'demo_exists',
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
        'NAME' => 'Зимняя коллекция',
        'CODE' => 'winter_collection',
    ]);

    echo 'Код занят: ', var_export($element->isExistsMnemonicCode('winter_collection', null, $iblockId), true), PHP_EOL;
    echo 'Свой элемент: ', var_export($element->isExistsMnemonicCode('winter_collection', $elementId, $iblockId), true), PHP_EOL;
    echo 'Код свободен: ', var_export($element->isExistsMnemonicCode('summer_sale', null, $iblockId), true), PHP_EOL;
    echo 'Пустой код: ', var_export($element->isExistsMnemonicCode('', null, $iblockId), true), PHP_EOL;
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
Код занят: true
Свой элемент: false
Код свободен: false
Пустой код: false
```

## Смотрите также

- [Получить свободный символьный код](get-unique-mnemonic-code.md)
- [Построить уникальный символьный код](create-mnemonic-code.md)
